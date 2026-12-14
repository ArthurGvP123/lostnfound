# Functional Specification Document (FSD) for Lost n Found

This document details the frontend SPA architecture, route map and access matrix, module-level functional behavior, error handling, and actual implementation limitations for the **Lost n Found** web application.

## 1. System Overview and Architecture
Lost n Found is built as a Single Page Application (SPA) using **React 19**, **Vite 7**, and **Styled-Components v6**, connected directly to **Google Firebase v12** serverless services alongside **Cloudinary Media API** (via **Axios**) and **EmailJS Browser SDK**.

```mermaid
flowchart TD
    User["User (Reporter / Searcher)"] --> SPA["React 19 SPA (Vite 7 + React Router v7)"]
    SPA --> Context["AuthContext (onAuthStateChanged)"]
    SPA --> FBAuth["Firebase Authentication (Email/Password and Google)"]
    SPA --> Firestore[("Cloud Firestore (users, posts, chats, messages)")]
    SPA --> Cloudinary["Cloudinary REST API via Axios (Posts, Avatars, Chat)"]
    SPA --> Cropper["React Easy Crop + Canvas API (1:1 Avatar)"]
    SPA --> EmailJS["EmailJS Browser SDK (New Message Email Alerts)"]
```

## 2. Route Map and Access Matrix (RBAC & Data Ownership)
| Route | Page | Public (Logged Out) | Authenticated User | Route Guard / Check | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/login` | `Login.jsx` | Yes | Yes (no reverse guard) | None | Email/Password and Google Sign-In page |
| `/register` | `Register.jsx` | Yes | Yes (no reverse guard) | None | Manual Email/Password account registration |
| `/` | `Home.jsx` | No | Yes | `PrivateRoute` | Real-time catalog of `open` lost & found posts |
| `/add-post` | `AddPost.jsx` | No | Yes | `PrivateRoute` | Dual `lost`/`found` report creation (up to 5 photos) |
| `/manage-posts` | `ManagePosts.jsx` | No | Yes | `PrivateRoute` + `userId == uid` query | User-owned post management (`lost`, `found`, `resolved`) |
| `/chat` | `Chat.jsx` | No | Yes | `PrivateRoute` + `participants` filter | Two-panel real-time P2P chatroom |
| `/profile` | `Profile.jsx` | No | Yes | `PrivateRoute` | View/edit user info and 1:1 avatar cropper |
| `*` (Unmatched) | None | Blank screen | Blank screen | None | `src/App.jsx` does not define a `path="*"` fallback route |

### Access Control Model (*Single-Role + Resource Ownership*)
Lost n Found does not enforce hierarchical user roles (such as admin vs standard user). Every authenticated account has equal application privileges, while authorization is enforced at the **record-ownership** level:
* **`posts` Collection:** All authenticated users read active posts in `Home.jsx`, while only the report owner (`userId == currentUser.uid`) loads them in `ManagePosts.jsx`, marks them `resolved`, or deletes them. Conversely, `ItemCard.jsx` blocks the **Hubungi** action when `currentUser.uid === item.userId`.
* **`chats` & `messages` Sub-Collection:** Only UIDs listed in `participants` (`where("participants", "array-contains", currentUser.uid)`) view conversations in `Chat.jsx`, contribute to `unreadCount` in `Navbar.jsx`, and send or read messages.
* **`users` Collection:** Profile edits and avatar updates in `Profile.jsx` target exclusively `users/{currentUser.uid}`.

## 3. Functional Module Specifications

### Module FR-01: Authentication and Route Protection (`AuthContext.jsx`, `Login.jsx`, `Register.jsx`, `PrivateRoute.jsx`)
* **Session Listener (`AuthContext.jsx`):** `onAuthStateChanged` tracks Firebase Auth state globally and holds rendering children (`!loading && children`) until initial session resolution completes.
* **Route Guard (`PrivateRoute.jsx`):** Checks `currentUser` and redirects unauthenticated visitors to `/login` via `<Navigate to="/login" />`. `/login` and `/register` have no reverse guard for signed-in users.
* **Manual Registration (`Register.jsx` -> `register`):** Validates `name`, `phone`, `email`, and `password` (HTML `minLength="6"`), invokes `createUserWithEmailAndPassword(auth, email, password)`, and writes `users/{uid}` with `photoURL: ""`, `authProvider: "local"`, and `createdAt: new Date()`. Note: `register()` does not call `updateProfile` to set `displayName` on Firebase Auth, so `currentUser.displayName` remains `null` for email signups until the user saves their profile in `/profile`.
* **Email & Google Login (`Login.jsx` -> `login`, `loginWithGoogle`):**
  * Email login invokes `signInWithEmailAndPassword(auth, email, password)` and navigates to `/`.
  * Google Sign-In (`signInWithPopup(auth, new GoogleAuthProvider())`) is available only on `/login` (not on `/register`), checking `users/{uid}` and creating a new profile with `displayName`, `email`, `phone: ""`, `photoURL`, and `authProvider: "google"` if absent.
  * Submit and Google buttons are disabled (`disabled={loading}`) while authentication requests are in flight.

### Module FR-02: Dual Reporting and Cloudinary Multi-Upload (`AddPost.jsx`, `uploadImage.js`)
* **Post Type Toggle:** Switches between `lost` (`Barang Hilang`) and `found` (`Barang Ditemukan`). The `reward` checkbox (`Tawarkan Imbalan?`) renders only when `postType === 'lost'`.
* **Multi-Image Selection:** Accepts 1 to 5 image files (`accept="image/*"`). Exceeding 5 triggers `alert("Maksimal 5 foto per postingan!")`. Previews use `URL.createObjectURL(file)` and support selective removal.
* **Parallel Cloudinary Upload (`src/utils/uploadImage.js`):** `uploadToCloudinary(file)` posts `FormData` (`file` and `upload_preset`) via `axios.post` and returns `response.data.secure_url`. `AddPost.jsx` executes uploads concurrently with `Promise.all`.
* **Firestore Persistence (`posts`):** Reads `name` and `photoURL` from `users/{uid}` (with `currentUser` fallback), then calls `addDoc(collection(db, "posts"), ...)` with form fields, `type`, `imageUrls`, `mainImage: imageUrls[0]`, `userId`, `userEmail`, `userName`, `userPhoto`, `status: "open"`, `createdAt: serverTimestamp()`, and `searchKeywords` (`[title, location, category]` lowercased).
* **Back Navigation:** After a 2-second toast delay, redirects via `navigate(-1)` if `location.key !== "default"`, otherwise `/`. A floating `BackFab` button also triggers back navigation.

### Module FR-03: Real-Time Catalog, Multi-Criteria Filtering, and Detail Modal (`Home.jsx`, `ItemCard.jsx`)
* **Live Synchronization (`Home.jsx`):** Subscribes to `posts` via `onSnapshot` ordered by `createdAt` `desc`.
* **Client-Side Filtering (`filteredItems` & `resetFilters`):**
  * Enforces `item.status === 'open'` so `resolved` posts disappear from the home feed.
  * Splits items by `activeTab` (`lost` vs `found`) and renders `FabBtn` (`+`) linking to `/add-post`.
  * Matches `searchTerm` against `item.title` (case-insensitive) and applies AND filters for `filters.category` (8 categories), `filters.date` (`YYYY-MM-DD`), and `filters.location` (case-insensitive substring match).
  * `resetFilters()` clears all `filters` and `searchTerm` via both the **Reset** button in `FilterPanel` and **Hapus semua filter** inside `EmptyState`.
* **Card and Modal UI (`ItemCard.jsx`):**
  * Renders an interactive `SliderTrack` carousel with `‹` / `›` controls and `imgIndex + 1 / images.length` counter when multiple photos are present, falling back to `[item.imageUrl || "https://via.placeholder.com/400x300?text=No+Image"]`.
  * Shows `HILANG`/`DITEMUKAN` badges, location, `id-ID` formatted date, and an `Ada Imbalan` tag if `item.reward` is true.
  * Clicking a card opens the full detail modal (showing reporter avatar or fallback `https://via.placeholder.com/50?text=User`) with the **Hubungi** action (`handleContact`); the modal closes via `CloseButton` (`✕`) or clicking the `ModalOverlay` backdrop.

### Module FR-04: Chat Initiation, Self-Post Guard, and Real-Time P2P Chat (`ItemCard.jsx`, `Chat.jsx`, `Navbar.jsx`)
* **Self-Post Guard & Room Setup (`ItemCard.jsx` -> `handleContact`):**
  * Redirects to `/login` if `!currentUser`.
  * Opens `AlertBox` ("Postingan Anda Sendiri - Anda tidak dapat mengirim pesan ke diri sendiri.") when `currentUser.uid === item.userId`.
  * Otherwise queries `chats` (`where("participants", "array-contains", currentUser.uid)`) for an existing room with `item.userId`; if none exists, creates one via `addDoc(collection(db, "chats"), ...)` with `participants`, `userInfo`, `lastMessage: ""`, `lastMessageTimestamp`, `createdAt`, and `unreadCounts: { [currentUser.uid]: 0, [item.userId]: 0 }`, then navigates to `/chat`.
* **Conversation List, Mobile Layout, & Live Messages (`Chat.jsx`):**
  * Subscribes to `chats` (`where("participants", "array-contains", currentUser.uid)`, `orderBy("lastMessageTimestamp", "desc")`). On viewports `<= 768px`, `$active={!!activeChat}` hides `Sidebar` and displays a full-screen `ChatWindow` with a `←` back button (`setActiveChat(null)`).
  * `handleSelectChat` performs an **optimistic UI update** setting `unreadCount: 0` in local state before updating `unreadCounts.{uid}: 0` in Firestore.
  * Subscribes to `chats/{activeChat.id}/messages` (`orderBy("createdAt", "asc")`) for text and image (`type: 'image'`) messages, auto-scrolling to the bottom and opening a click-to-dismiss `ImageModal` on image click.
* **Sending Text and Images (`sendMessage`):**
  * Uploads attached images to Cloudinary via `uploadToCloudinary`; while `uploading` is true, the text input and submit button are disabled with placeholder `"Mengupload gambar..."`. Once uploaded, it sends a `type: 'image'` message with `lastMessage: '📷 Mengirim Foto'`.
  * Runs `addDoc` on `messages` followed sequentially (without `writeBatch`) by `updateDoc` on `chats/{chatId}` to update `lastMessage`, `lastMessageTimestamp: serverTimestamp()`, and atomically increment `unreadCounts.{otherUserId}` via `increment(1)`.

### Module FR-05: Incoming Message Email Notifications (`Chat.jsx`)
* At the end of `sendMessage`, if `activeChat.otherUser.email` is present, invokes `emailjs.send(SERVICE_ID, TEMPLATE_ID, templateParams, PUBLIC_KEY)` with `{ to_email, to_name, from_name, message }`.
* Delivery errors are caught via `.catch(err => console.error("Email error:", err))` so chat persistence is never blocked.

### Module FR-06: Post Management and Case Resolution (`ManagePosts.jsx`)
* **Manual Fetch (`fetchPosts`):** Runs `getDocs(query(collection(db, "posts"), where("userId", "==", currentUser.uid)))` and sorts by `createdAt.seconds` descending in JavaScript to avoid composite index dependencies, paired with a manual `RefreshBtn`.
* **Three Status Tabs:** `Barang Hilang` (`type === 'lost' && status !== 'resolved'`), `Ditemukan` (`type === 'found' && status !== 'resolved'`), and `Selesai` (`status === 'resolved'`), each showing live item counts.
* **Post Deletion (`confirmDelete`):** Prompts confirmation before calling `deleteDoc(doc(db, "posts", selectedPostId))` and refreshing the list.
* **Case Resolution & Donation Modal (`confirmResolve`):**
  * `showResolveModal` records finder source: `Pengguna Lost N Found` (`'internal'`) or `Pihak Luar / Ditemukan Sendiri` (`'external'`).
  * Updates `posts/{selectedPostId}` with `{ status: 'resolved', foundBy: finderType, resolvedAt: new Date() }`.
  * Opens `showDonationModal` displaying copyable BCA (`4621123828`) and ShopeePay (`081298460793`) details with a 5-second countdown locking the close button.

### Module FR-07: Self-Service Profile and 1:1 Avatar Cropping (`Profile.jsx`, `cropImage.js`)
* **Profile Text Updates (`handleSaveProfile` & `handleEditToggle`):** Validates non-empty name, updates `name` and `phone` in `users/{uid}` and `displayName` in Firebase Auth (`updateProfile`), and shows a success toast (`ToastContainer` auto-dismissing after `3000ms`). Clicking **Batal** resets `editForm` to the stored `userData` values, while email remains read-only.
* **Interactive Cropping (`react-easy-crop` + `getCroppedImg`):**
  * Reads selected files via `FileReader` and opens a `1:1` cropper modal with pan (`crop`) and `zoom` controls.
  * `getCroppedImg(imageSrc, croppedAreaPixels)` in `src/utils/cropImage.js` draws onto an HTML5 `<canvas>` and exports a JPEG Blob (`image/jpeg`, quality `1`), uploads to Cloudinary, and updates `photoURL` in Firebase Auth and Firestore `users/{uid}`.
* **Avatar Deletion (`handleDeletePhoto`):** When a custom photo is active (`displayImage !== defaultAvatar`), clicking edit reveals `Ganti Foto` and `Hapus`; confirming deletion resets `photoURL: ""` in Auth and Firestore, reverting to `src/assets/anonim.jpg`.

### Module FR-08: Global Navigation, Unread Badge, and Logout Confirmation (`Navbar.jsx`)
* **Navbar Profile Sync & Interactions:** Loads `name` and `photoURL` from `users/{uid}` (falling back to `currentUser` and `defaultAvatar`, with an `onError` image fallback to `defaultAvatar`). Clicking the **LOSTNFOUND** brand navigates to `/`, and a `mousedown` document listener on `menuRef` closes the dropdown when clicking outside.
* **Real-Time Unread Badge:** Subscribes via `onSnapshot` to `chats` (`where("participants", "array-contains", currentUser.uid)`), summing `unreadCounts[currentUser.uid]` across rooms (`9+` cap on the icon) and showing the exact count in the dropdown menu.
* **Logout Modal:** Clicking `Keluar` closes the dropdown and opens `showLogoutModal`; confirming calls `logout()` (`signOut(auth)`) and navigates to `/login`.

## 4. Error Handling and Security Notes
* **Authentication Errors (`Login.jsx`, `Register.jsx`, `Navbar.jsx`):** `Login.jsx` catches email login errors with `"Email atau password salah."` and Google login errors with `"Gagal login dengan Google."` without inspecting `err.code` (such as `auth/too-many-requests`, `auth/network-request-failed`, or `auth/popup-closed-by-user`). `Register.jsx` displays `"Gagal mendaftar: " + err.message`, whereas `confirmLogout` in `Navbar.jsx` only logs `signOut` errors to the console.
* **Cloudinary Upload Errors & Preset Exposure (`src/utils/uploadImage.js`, `AddPost.jsx`, `Profile.jsx`, `Chat.jsx`):** `uploadToCloudinary` does not pre-check empty `VITE_CLOUDINARY_*` variables before `axios.post` and does not validate that `response.data?.secure_url` is defined before returning; failed requests throw to callers' `try / catch` blocks and trigger `alert()`. Moreover, the *unsigned upload preset* exposes `VITE_CLOUDINARY_CLOUD_NAME` and `VITE_CLOUDINARY_UPLOAD_PRESET` in the client bundle.
* **Firestore, Listener, and Web API Errors:**
  * `Home.jsx` handles `onSnapshot` errors in its second callback (logs to console and stops the spinner).
  * `ManagePosts.jsx`, `Profile.jsx`, and `ItemCard.jsx` wrap writes in `try / catch` with `alert()` or console logs.
  * `Navbar.jsx` (`fetchUserData`) falls back to `defaultAvatar` when `getDoc` fails; in contrast, `fetchUserData` in `Profile.jsx` and `copyToClipboard` (`navigator.clipboard.writeText`) in `ManagePosts.jsx` omit `try / catch` blocks.
  * `onSnapshot` listeners in `Chat.jsx` and `Navbar.jsx` currently omit an error callback, and `emailjs.send` failures in `Chat.jsx` are only logged via `.catch()` without retries or UI alerts.
* **Contact Privacy & Stale Denormalized Data (`AddPost.jsx`, `Profile.jsx`):** `posts` documents store `userEmail` even though it is not rendered in `ItemCard.jsx`, meaning direct Firestore queries can still read it if rules expose `posts` to all authenticated users. Updating name or avatar in `Profile.jsx` also does not propagate to existing `posts` (`userName`, `userPhoto`) or `chats` (`userInfo`).
* **Recommended Firestore Security Rules:**
  * `users/{uid}`: Readable by authenticated users for reporter/chat metadata; writable only when `request.auth.uid == uid`.
  * `posts/{postId}`: Readable by authenticated users; creates must enforce `request.resource.data.userId == request.auth.uid`; updates and deletes allowed only when `resource.data.userId == request.auth.uid`.
  * `chats/{chatId}` and `messages/{messageId}`: Readable and writable only if `request.auth.uid` is listed in `participants`.

## 5. Known Limitations
* **EmailJS Placeholders in Source (`Chat.jsx`):** `SERVICE_ID` (`"service_xxxx"`), `TEMPLATE_ID` (`"template_xxxx"`), and `PUBLIC_KEY` (`"user_xxxx"`) in lines 14 to 16 of `src/pages/Chat.jsx` are still placeholder strings rather than `VITE_*` environment variables, causing email notifications to fail silently in the console until real credentials are configured.
* **Missing Auth `displayName` on Email Signup (`AuthContext.jsx`, `Chat.jsx`):** `register()` writes `name` to Firestore `users/{uid}` without calling `updateProfile`, leaving `currentUser.displayName` as `null` until the user saves their profile in `/profile` and causing EmailJS `from_name` to fall back to `"Seseorang"`.
* **No Fallback `path="*"` Route & No Auth Reverse Guard (`App.jsx`, `Login.jsx`, `Register.jsx`):** Unmatched paths render a blank screen because no wildcard `*` route is defined, already signed-in users are not redirected away from `/login` or `/register`, and Google Sign-In is available only on `/login` (not on `/register`).
* **Cropping Scope, Client File-Size Validation, & Object URL Leaks (`Profile.jsx`, `AddPost.jsx`, `Chat.jsx`):** Interactive cropping (`react-easy-crop`) is implemented only for profile avatars in `Profile.jsx`, not for post images in `AddPost.jsx` or chat attachments in `Chat.jsx`. Upload inputs lack pre-upload `file.size` checks in JavaScript, and `AddPost.jsx` calls `URL.createObjectURL(file)` without `URL.revokeObjectURL` on removal or unmount.
* **Search Matches `title` Only (`Home.jsx`):** While `AddPost.jsx` stores `searchKeywords` (`[title, location, category]`), the main search bar in `Home.jsx` filters solely on `item.title` (location and category use separate filter panel inputs).
* **Chat Initiation Does Not Auto-Select Room (`ItemCard.jsx`, `Chat.jsx`):** Navigating from **Hubungi** in `ItemCard.jsx` opens `/chat` without passing `chatId` in `location.state`, requiring the user to pick the conversation from the `Chat.jsx` sidebar.
* **Duplicate Chat Rooms, `userEmail` Source, & Sequential Chat Writes (`ItemCard.jsx`, `Chat.jsx`):** Because `chats` uses auto-generated IDs (`addDoc`) instead of deterministic combined-UID keys, rapid concurrent clicks could create duplicate rooms, and line 112 of `ItemCard.jsx` reads `item.userEmail` rather than `otherUserData.email`. In `Chat.jsx` (`sendMessage`), `addDoc` on `messages` and `updateDoc` on `chats/{chatId}` execute sequentially without `writeBatch`.
* **Orphaned Media in Cloudinary (`ManagePosts.jsx`, `Profile.jsx`):** Deleting a post or replacing/removing a profile photo removes only the Firestore record or URL; previous Cloudinary assets remain stored because deletion requires a server-side Cloudinary Admin API secret.
* **No In-Place Post Editing, Pagination, or Account Recovery (`Home.jsx`, `ManagePosts.jsx`):** Published posts cannot be edited (only resolved or deleted), `Home.jsx` loads all `posts` documents into client memory without pagination, and there are no self-service forgot/change password, email verification, or account deletion flows.
* **Vite Template Leftovers, Favicon Path, & HTML Lang Attribute (`App.css`, `index.html`):** `src/App.css`, `src/assets/react.svg`, and `public/vite.svg` remain unused in the repository, and `index.html` keeps `<html lang="en">` alongside a relative backslash icon path (`href="public\assets\logo.png"`).
