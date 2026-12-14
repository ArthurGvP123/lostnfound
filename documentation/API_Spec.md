# API and Service Integration Specification for Lost n Found

This document defines the external integration contracts (**Cloudinary Media API** via **Axios** and **EmailJS Browser SDK**) alongside **Firebase Authentication** and **Cloud Firestore** data operations used by **Lost n Found**.

Because Lost n Found is built as a pure client-side Single Page Application (SPA) without its own backend REST server, the application does not expose endpoints that return HTTP status codes. Every API-related function in the codebase acts as an outbound client handling both success (`200 OK`) and non-200 failure responses from external services.

## 1. External API and SDK Integrations

### A. Cloudinary Image Upload API
Used by the shared utility `src/utils/uploadImage.js` (`uploadToCloudinary`) to upload post photos (`AddPost.jsx`), cropped avatars (`Profile.jsx`), and chat proof images (`Chat.jsx`) via an *unsigned upload preset*.
* **Endpoint:** `POST https://api.cloudinary.com/v1_1/{CLOUD_NAME}/image/upload`
* **HTTP Client:** `axios.post` (`axios: ^1.13.2`)
* **Content-Type:** `multipart/form-data`
* **Environment Variables:** `VITE_CLOUDINARY_CLOUD_NAME`, `VITE_CLOUDINARY_UPLOAD_PRESET`

#### Request Body (FormData)
| Parameter | Type | Required | Value / Description |
| :--- | :--- | :--- | :--- |
| `file` | `File` / `Blob` | Yes | User-selected image file or JPEG Blob produced by `getCroppedImg` |
| `upload_preset` | `string` | Yes | Value from `import.meta.env.VITE_CLOUDINARY_UPLOAD_PRESET` |

*(Implementation note: `src/utils/uploadImage.js` sends only `file` and `upload_preset` without a `folder` field, relying on the preset configuration in the Cloudinary dashboard. The `axios.post` call also omits `timeout`, `AbortController`, and `onUploadProgress` options, relying on default browser network timeouts.)*

#### Success Response (`200 OK`)
```json
{
  "secure_url": "https://res.cloudinary.com/<cloud_name>/image/upload/v1700000000/sample.jpg",
  "public_id": "sample"
}
```
* **Application Mapping:** `uploadToCloudinary(file)` returns `response.data.secure_url` directly. Note: the function does not currently verify whether `response.data.secure_url` is non-empty before returning.

#### Sample Non-200 Error Response from Cloudinary (`400 Bad Request` / `401 Unauthorized`)
```json
{
  "error": {
    "message": "Upload preset must be whitelisted for unsigned uploads"
  }
}
```

#### Error Responses (Non-200 & Axios Behavior)
Unlike `fetch()`, which resolves non-200 responses and requires an explicit `if (!response.ok)` check, **Axios automatically throws an `AxiosError` (rejects the promise) for every HTTP status outside `2xx` (`< 200` or `>= 300`)**. In `src/utils/uploadImage.js`, the `catch (error)` block logs `"Gagal upload gambar:"` to the console and rethrows (`throw error`) without branching on specific HTTP status codes.

| Condition / HTTP Status | Common Cause | Application Behavior (`uploadImage.js` & Callers) |
| :--- | :--- | :--- |
| **Undefined Env Vars / `404 Not Found`** | Missing `VITE_CLOUDINARY_CLOUD_NAME` or `VITE_CLOUDINARY_UPLOAD_PRESET`, or unregistered cloud name | `axios.post` sends a request with `undefined` or an invalid path segment, causing an HTTP rejection (`400`/`404`) from Cloudinary |
| **`400 Bad Request`** | Invalid or signed upload preset, empty/`null` file payload, or unsupported image format | Axios throws `AxiosError` -> `uploadToCloudinary` rethrows -> caller aborts |
| **`401 Unauthorized`** | Invalid cloud name or unauthorized preset configuration | Axios throws `AxiosError` -> `AddPost.jsx`, `Profile.jsx`, and `Chat.jsx` abort Firestore writes |
| **`413 Payload Too Large`** | File size exceeds Cloudinary plan limits | Axios throws `AxiosError` -> caller displays `alert()` and cancels saving |
| **`5xx Server Error` / Network Error** | Temporary Cloudinary outage or lost connectivity | Caught in caller `try / catch` blocks and surfaced as a UI alert |

* **Per-Caller Behavior on Non-200:**
  * `AddPost.jsx` (`handleSubmit`): `Promise.all` fails immediately if any image returns non-200, no document is written to `posts`, and the UI shows `alert("Gagal memposting: " + error.message)` (displaying the generic `AxiosError` string such as `"Request failed with status code 400"` without extracting `error.response?.data?.error?.message`).
  * `Profile.jsx` (`handleSaveCrop`): Updates to `photoURL` in Firebase Auth and `users/{uid}` are skipped, and the UI shows `alert("Gagal memproses gambar.")`.
  * `Chat.jsx` (`handleImageUpload`): `sendMessage` is not invoked, `uploading` resets in `finally`, and the UI shows `alert("Gagal upload gambar.")`.

### B. EmailJS Browser Notification SDK
Used in `src/pages/Chat.jsx` (`@emailjs/browser: ^4.4.1`) to trigger automated email notifications to the recipient whenever a new text or image message is sent.
* **Underlying REST Endpoint:** `POST https://api.emailjs.com/api/v1.0/email/send`
* **SDK Method:** `emailjs.send(SERVICE_ID, TEMPLATE_ID, templateParams, PUBLIC_KEY)`
* **Current Constants (`src/pages/Chat.jsx`):** `SERVICE_ID = "service_xxxx"`, `TEMPLATE_ID = "template_xxxx"`, `PUBLIC_KEY = "user_xxxx"` (currently placeholder constants in source code that must be replaced with active EmailJS credentials for live email delivery).

#### `templateParams` Payload
| Parameter | Type | Source Value | Description |
| :--- | :--- | :--- | :--- |
| `to_email` | `string` | `activeChat.otherUser.email` | Recipient email address |
| `to_name` | `string` | `activeChat.otherUser.displayName` | Recipient display name |
| `from_name` | `string` | `currentUser.displayName \|\| "Seseorang"` | Sender display name |
| `message` | `string` | `textPreview` | Message text or `'📷 Mengirim Foto'` for image attachments |

#### Success Response (`200 OK`)
The SDK resolves with an `EmailJSResponseStatus` object containing status `200` and text `"OK"` once EmailJS accepts the payload.

#### Sample Non-200 Error Response (`EmailJSResponseStatus`)
```json
{
  "status": 400,
  "text": "The service ID is invalid or not found."
}
```

#### Error Responses (Non-200 & Handling in `Chat.jsx`)
| Condition / HTTP Status | Common Cause | Application Behavior (`Chat.jsx`) |
| :--- | :--- | :--- |
| **Missing Recipient Email (Pre-Call)** | `activeChat.otherUser.email` is empty or `undefined` (legacy post without `userEmail` or fallback `otherUserInfo`) | `emailjs.send` is silently skipped without console logs or UI notifications |
| **`400 Bad Request`** | Invalid or placeholder `SERVICE_ID` / `TEMPLATE_ID` (`*_xxxx`), or mismatched template variables | Promise rejects with `EmailJSResponseStatus`, caught by `.catch(err => console.error("Email error:", err))` without UI alerts |
| **`401` / `403 Forbidden`** | Invalid `PUBLIC_KEY` or domain blocked by EmailJS security allowlist | Caught by `.catch(...)` and logged to console; the Firestore chat message remains saved |
| **`429 Too Many Requests`** | EmailJS daily or monthly sending quota exceeded | Caught by `.catch(...)` and logged to console without interrupting chat flow |
| **`5xx Server Error` / Network Error** | Temporary EmailJS service outage or network failure | Caught asynchronously in background without blocking message delivery |

### C. Supporting External Services (Placeholder Media, Image CDN, & Font CDN)
* **Via Placeholder (`via.placeholder.com`):** Used as fallback image URLs when image arrays or avatar fields are empty in `ItemCard.jsx` (`https://via.placeholder.com/400x300?text=No+Image` and `https://via.placeholder.com/50?text=User`) and `ManagePosts.jsx` (`https://via.placeholder.com/60`). If the external host is unreachable or blocked, fallback images fail to render.
* **Cloudinary Media `onError` Handling (`res.cloudinary.com`):** Avatar elements in `Navbar.jsx`, `Profile.jsx`, and `Chat.jsx` headers/sidebars include `onError` fallbacks to `defaultAvatar`. Conversely, item `<img>` elements in `ItemCard.jsx`, thumbnails in `ManagePosts.jsx`, and image message bubbles in `Chat.jsx` lack `onError` fallback handlers if Cloudinary returns HTTP `404` or `403`.
* **Google Fonts CSS CDN (`fonts.googleapis.com`):** `src/index.css` imports the `Plus Jakarta Sans` font family (weights 400 to 800) via `@import url(...)`.

## 2. Firebase Authentication Operation Contracts
Initialized in `src/firebase.js` using `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, and `VITE_FIREBASE_APP_ID`. (Note: although `VITE_FIREBASE_STORAGE_BUCKET` is passed into `firebaseConfig`, Firebase Storage (`getStorage`) is neither imported nor used because all media uploads target Cloudinary.)

| Operation | SDK Method | Input | Behavior / Output |
| :--- | :--- | :--- | :--- |
| Monitor Auth Session | `onAuthStateChanged` | `auth`, callback | Tracks authentication state in `AuthContext.jsx` before rendering app routes |
| Email Registration | `createUserWithEmailAndPassword` | `auth`, `email`, `password` | Creates Auth user and writes profile to `users/{uid}` |
| Email Login | `signInWithEmailAndPassword` | `auth`, `email`, `password` | Authenticates user and navigates to `/` |
| Google Sign-In | `signInWithPopup` | `auth`, `GoogleAuthProvider` | Checks `users/{uid}`; if absent, provisions a new profile with `authProvider: "google"` |
| Update Auth Profile | `updateProfile` | `auth.currentUser`, `{ displayName }` or `{ photoURL }` | Syncs display name or avatar URL (including clearing to `""`) in `Profile.jsx` |
| Sign Out | `signOut` | `auth` | Ends active session from `Navbar.jsx` after modal confirmation and navigates to `/login` |

## 3. Cloud Firestore Operation Contracts (CRUD & Real-Time)

| Collection / Path | Operation | Source Module | Operation Description |
| :--- | :--- | :--- | :--- |
| `users/{uid}` | `setDoc` | `AuthContext.jsx` | Creates user profile on manual signup (`local`) or first Google login (`google`) |
| `users/{uid}` | `getDoc` | `Navbar.jsx`, `Profile.jsx`, `AddPost.jsx`, `ItemCard.jsx`, `AuthContext.jsx` | Fetches user name, email, phone, and avatar URL |
| `users/{uid}` | `updateDoc` | `Profile.jsx` | Updates `name`, `phone`, or `photoURL` (including clearing to `""`) |
| `posts` | `query(orderBy createdAt desc)` (`onSnapshot`) | `Home.jsx` | Streams all posts in real time for the home catalog |
| `posts` | `addDoc` | `AddPost.jsx` | Saves new `lost`/`found` report with `status: "open"`, `imageUrls`, and `searchKeywords` |
| `posts` | `query(where userId == uid)` (`getDocs`) | `ManagePosts.jsx` | Fetches posts created by the signed-in user |
| `posts/{id}` | `updateDoc` / `deleteDoc` | `ManagePosts.jsx` | Marks a post `resolved` (`foundBy`, `resolvedAt`) or deletes it |
| `chats` | `query(where participants array-contains uid)` (`getDocs` / `onSnapshot`) | `ItemCard.jsx`, `Navbar.jsx` | Checks existing rooms and sums total `unreadCounts` for Navbar badges |
| `chats` | `query(where participants, orderBy lastMessageTimestamp desc)` (`onSnapshot`) | `Chat.jsx` | Streams user's chat rooms sorted by latest message |
| `chats` | `addDoc` | `ItemCard.jsx` | Creates a new chat document with `userInfo` and zeroed `unreadCounts` |
| `chats/{chatId}` | `updateDoc` | `Chat.jsx` | Resets `unreadCounts.{uid}` to `0` or increments `unreadCounts.{otherUserId}` via `increment(1)` and updates `lastMessage` |
| `chats/{chatId}/messages` | `query(orderBy createdAt asc)` (`onSnapshot`) & `addDoc` | `Chat.jsx` | Sends text/image messages and streams message history in real time |

*(Firestore data consistency and partial-failure notes: in `ItemCard.jsx`, setting `userInfo[item.userId].email` during chat creation reads `item.userEmail` from `posts` rather than `otherUserData.email` fetched from `users/{uid}`. In addition, `AuthContext.jsx` (`createdAt`) and `ManagePosts.jsx` (`resolvedAt`) write client `new Date()` instances, whereas `AddPost.jsx` and `Chat.jsx` use `serverTimestamp()`. In `AuthContext.jsx` (`register`), if `createUserWithEmailAndPassword` succeeds while `setDoc` to `users/{uid}` fails, the Auth user remains signed in without a `deleteUser` rollback. Likewise, sequential operations across Cloudinary, `updateProfile`, and `updateDoc` in `Profile.jsx` (`handleSaveProfile`, `handleSaveCrop`, `handleDeletePhoto`) have no rollback if a later step fails. In `Chat.jsx` (`sendMessage`), `addDoc` to `messages` and `updateDoc` on `chats/{chatId}` run sequentially without a `writeBatch`; furthermore, `sendMessage` catches Firestore errors internally without rethrowing, while `handleTextSubmit` invokes `sendMessage` without `await` and clears `newMessage` immediately, meaning failed text sends disappear without a UI error and `handleImageUpload`'s `catch` only traps `uploadToCloudinary` errors.)*

## 4. Firebase Web SDK Error Handling (Auth & Firestore)
Instead of direct REST calls, **Firebase Authentication** and **Cloud Firestore** are accessed through the **Firebase Web SDK**, which maps failed HTTP/RPC responses (`400`, `401`, `403`, `404`, `5xx`) into `FirebaseError` objects (`error.code` and `error.message`, such as `permission-denied` or `failed-precondition`):
* **Authentication Errors (`Login.jsx`, `Register.jsx`, `AuthContext.jsx`, `Navbar.jsx`):**
  * `Login.jsx` catches email login errors with `"Email atau password salah."` and Google login errors with `"Gagal login dengan Google."` without inspecting `err.code` (so `auth/network-request-failed`, `auth/too-many-requests`, and `auth/popup-closed-by-user` produce the same static messages; errors inside `loginWithGoogle` in `AuthContext.jsx` are logged and rethrown via `throw error`).
  * `Register.jsx` catches errors such as `auth/email-already-in-use` or `auth/weak-password` (as well as Firestore `setDoc` errors) and renders `"Gagal mendaftar: " + err.message`.
  * `AuthContext.jsx` (`onAuthStateChanged`) omits the optional error callback for session/token errors, and `Navbar.jsx` (`confirmLogout`) logs `signOut` errors to the console without a UI alert.
* **Firestore Read/Write Errors (`Home.jsx`, `AddPost.jsx`, `ManagePosts.jsx`, `Profile.jsx`, `ItemCard.jsx`, `Chat.jsx`):**
  * **Surfaced in UI (`alert()`):** `AddPost.jsx` (`"Gagal memposting: " + error.message`), `ManagePosts.jsx` (`"Gagal menghapus."`, `"Gagal update status."`), `Profile.jsx` (`"Gagal menyimpan profil."`, `"Gagal menghapus foto."`), and `ItemCard.jsx` (`"Gagal memulai percakapan."`).
  * **Handled via State / Console:** `Home.jsx` attaches a second error callback to `onSnapshot` to log errors and stop the loading spinner (`setLoading(false)`); `ManagePosts.jsx` (`fetchPosts`) and `Chat.jsx` (`handleSelectChat`, `sendMessage`) only log errors to the console (without UI alerts or rethrowing); `Navbar.jsx` (`fetchUserData`) falls back to `defaultAvatar` when `getDoc` fails.
  * **Unhandled Error Paths:** Both `onSnapshot` listeners in `Chat.jsx` (the chat room list requiring a Composite Index and prone to `failed-precondition`, plus the messages listener) and the `unreadCount` `onSnapshot` listener in `Navbar.jsx` omit error callbacks for index or `permission-denied` failures, and `fetchUserData` in `Profile.jsx` is not wrapped in `try / catch`.

## 5. Browser Web API Usage
* **Clipboard API (`ManagePosts.jsx`):** `copyToClipboard` invokes `navigator.clipboard.writeText(text)` to copy BCA and ShopeePay donation numbers without a `try / catch` block or permission check on non-HTTPS origins.
* **HTML5 Canvas API (`src/utils/cropImage.js`):** `createImage` sets `crossOrigin = "anonymous"` with `'load'` and `'error'` listeners, and `getCroppedImg` draws the cropped region onto `<canvas>` before exporting via `canvas.toBlob(..., 'image/jpeg', 1)` for Cloudinary upload. Error note: if `canvas.getContext('2d')` returns `null`, the function returns `null` rather than throwing, which triggers a Cloudinary HTTP `400` rejection if passed to `uploadToCloudinary(null)`.
* **FileReader & Object URL (`Profile.jsx`, `AddPost.jsx`):** `Profile.jsx` reads selected avatar files with `FileReader.readAsDataURL` attaching only `'load'` (without `'error'`) for `react-easy-crop`, while `AddPost.jsx` creates grid previews with `URL.createObjectURL(file)` without calling `URL.revokeObjectURL` on removal or unmount.
