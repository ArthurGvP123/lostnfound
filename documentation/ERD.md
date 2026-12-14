# Entity Relationship Diagram (ERD) and Data Dictionary for Lost n Found

This document maps the **Cloud Firestore (NoSQL)** database schema for **Lost n Found**, covering collection relationships, sub-collections, field structures, data types, denormalization rules, and index requirements.

## 1. Firestore Collection Relationship Diagram
```mermaid
erDiagram
    USERS ||--o{ POSTS : "reports (userId)"
    USERS }o--o{ CHATS : "participates (participants)"
    CHATS ||--o{ MESSAGES : "contains sub-collection"

    USERS {
        string uid PK
        string name
        string email
        string phone
        string photoURL
        string authProvider "local | google"
        timestamp createdAt
    }

    POSTS {
        string id PK
        string userId FK
        string userName
        string userEmail
        string userPhoto
        string type "lost | found"
        string title
        string category
        string date "YYYY-MM-DD"
        string location
        string description
        boolean reward
        array imageUrls
        string mainImage
        array searchKeywords
        string status "open | resolved"
        timestamp createdAt
        string foundBy "optional: internal | external"
        timestamp resolvedAt "optional on resolution"
    }

    CHATS {
        string chatId PK
        array participants
        map userInfo
        string lastMessage
        timestamp lastMessageTimestamp
        timestamp createdAt
        map unreadCounts
    }

    MESSAGES {
        string messageId PK
        string senderId FK
        string text "text or image URL"
        string type "text | image"
        timestamp createdAt
    }
```
* **Note on `POSTS` vs `CHATS` Relationship:** The `chats` collection does not store a `postId` foreign key referencing `posts`. When **Hubungi** is clicked in `ItemCard.jsx`, the app checks `participants` (`[currentUser.uid, item.userId]`) globally so each user pair shares one general chat room across all posts.

## 2. Data Dictionary

### Collection `users/{uid}`
Stores registered user profiles. Document ID matches the Firebase Authentication `uid`. Auth synchronization note: `register()` in `AuthContext.jsx` writes `name` to `users/{uid}` without calling `updateProfile()` on Firebase Auth (leaving `currentUser.displayName` as `null` until updated via `Profile.jsx`, whereas `Chat.jsx` reads `currentUser.displayName` for the EmailJS `from_name` payload).

| Field | Data Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `uid` | `string` | Yes | Primary key, equal to Firebase Auth UID |
| `name` | `string` | Yes | Full display name (or Google `displayName`) |
| `email` | `string` | Yes | Registered email address |
| `phone` | `string` | Conditional | WhatsApp number (required on manual signup; defaults to `""` on first Google login) |
| `photoURL` | `string` | No | Cloudinary or Google avatar URL (set to `""` on manual signup or when removed in `Profile.jsx`) |
| `authProvider` | `string` | Yes | Authentication origin: `local` or `google` |
| `createdAt` | `timestamp` | Yes | Account creation timestamp (written via client `new Date()` in `AuthContext.jsx`) |

### Collection `posts/{postId}`
Stores all lost (`lost`) and found (`found`) item reports.

| Field | Data Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | `string` | Yes | Short item title |
| `category` | `string` | Yes | One of 8 categories: `Elektronik`, `Dokumen`, `Hewan Peliharaan`, `Kunci`, `Aksesoris`, `Tas/Dompet`, `Kendaraan`, `Lainnya` |
| `date` | `string` | Yes | Incident date formatted as `YYYY-MM-DD` (used by the date filter in `Home.jsx`, while cards and lists display `createdAt`) |
| `location` | `string` | Yes | Estimated lost or found location |
| `description` | `string` | Yes | Distinguishing marks, contents, or brief chronology |
| `reward` | `boolean` | Yes | Reward indicator (defaults to `false`; only rendered in `lost` mode, though `AddPost.jsx` does not reset it if switching from `lost` to `found`) |
| `type` | `string` | Yes | Report type: `lost` or `found` |
| `imageUrls` | `array<string>` | Yes | List of Cloudinary `secure_url` values (minimum 1, maximum 5 photos) |
| `mainImage` | `string` | Yes | Copy of `imageUrls[0]` used as primary thumbnail (prioritized when rendering thumbnails in `ManagePosts.jsx`) |
| `userId` | `string` | Yes | Foreign key referencing reporter's `users.uid` |
| `userEmail` | `string` | Yes | Reporter email (stored in `posts` and read by `ItemCard.jsx` for `chats.userInfo`, but omitted from public cards/modals per `BR-05`) |
| `userName` | `string` | Yes | Denormalized reporter name at submission time (falls back to `"Pengguna"`) |
| `userPhoto` | `string` | No | Denormalized reporter avatar URL |
| `status` | `string` | Yes | Report status: `open` (initial) or `resolved` (closed) |
| `createdAt` | `timestamp` | Yes | Server timestamp of report creation (used for sorting and date display in `ItemCard.jsx` and `ManagePosts.jsx`) |
| `searchKeywords` | `array<string>` | Yes | Lowercased keyword array: `[title, location, category]` |
| `foundBy` | `string` | Conditional | Set when marked `resolved`: `internal` or `external` |
| `resolvedAt` | `timestamp` | Conditional | Resolution timestamp in `ManagePosts.jsx` (written via client `new Date()`) |

### Collection `chats/{chatId}` and Sub-Collection `messages/{messageId}`
Stores P2P chat rooms and real-time text or image messages. Document IDs (`chatId`) are auto-generated by Cloud Firestore via `addDoc` (`ItemCard.jsx`) without storing `postId`, meaning concurrent clicks can create duplicate `chats` documents for the same UID pair.

**Parent Document (`chats/{chatId}`):**

| Field (`chats`) | Data Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `participants` | `array<string>` | Yes | Array containing exactly 2 UIDs (`[currentUser.uid, item.userId]`) |
| `userInfo` | `map` | Yes | Participant display metadata: `{ [uid]: { displayName: string, photoURL: string, email: string } }` (`displayName` falls back to `"User"`, while counterparty `email` is read from `item.userEmail` on `posts`) |
| `lastMessage` | `string` | Yes | Last message preview (`""` initially, message text, or `'📷 Mengirim Foto'` for images) |
| `lastMessageTimestamp` | `timestamp` | Yes | Server timestamp of last message for sidebar sorting |
| `createdAt` | `timestamp` | Yes | Server timestamp of room creation |
| `unreadCounts` | `map` | Yes | Unread message count per UID: `{ [uid]: number }` (atomically incremented via `increment(1)` and reset to `0`) |

**Sub-Collection (`chats/{chatId}/messages/{messageId}`):**

| Field (`messages`) | Data Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `text` | `string` | Yes | Message body text or Cloudinary `secure_url` when `type == 'image'` |
| `type` | `string` | Yes | Message payload type: `text` or `image` |
| `senderId` | `string` | Yes | Sender UID |
| `createdAt` | `timestamp` | Yes | Server timestamp when message was sent |

### NoSQL Denormalization, Data Lifecycle, and Fallback Compatibility
* Copied fields such as `userName`, `userEmail`, and `userPhoto` in `posts`, as well as `userInfo` in `chats`, are *point-in-time snapshots*. Updating a name or avatar in `Profile.jsx` updates `users/{uid}` and Firebase Auth without retroactively updating existing `posts` or `chats` documents.
* The `posts` collection stores `searchKeywords` for array indexing readiness, while active filtering in `Home.jsx` currently runs client-side via `posts.filter(...)`.
* For media compatibility, `ItemCard.jsx` retains a legacy fallback read for `item.imageUrl` when `imageUrls` is empty or missing, whereas `ManagePosts.jsx` prioritizes `post.mainImage` before `post.imageUrls[0]`.
* **Document Lifecycle and Orphaned Media:** The schema has no soft-delete fields (`deletedAt` or `isDeleted`). Deleting a post in `ManagePosts.jsx` executes `deleteDoc` directly on `posts/{id}` and deleting an avatar in `Profile.jsx` sets `photoURL: ""`, leaving older images in Cloudinary as orphaned media. Both `chats` and `messages` are append-only in v1.0 with no edit or delete operations.

## 3. Indexes and Primary Query Patterns
* `posts` (`Home.jsx` pattern): Query `orderBy("createdAt", "desc")` for the real-time home feed (automatic single-field index) with an `onSnapshot` error callback that clears the loading spinner. All documents are loaded into client memory without pagination and filtered client-side (`status == 'open'`, `type`, title, category, location, and incident `date`).
* `posts` (`ManagePosts.jsx` pattern): Query `where("userId", "==", currentUser.uid)` without `orderBy` to avoid composite index requirements; descending `createdAt.seconds` sorting runs in JavaScript.
* `chats` (`ItemCard.jsx` & `Navbar.jsx` pattern): Query `where("participants", "array-contains", currentUser.uid)` runs as a one-time `getDocs` lookup in `ItemCard.jsx` to check existing rooms and as a real-time `onSnapshot` listener (without an error callback) in `Navbar.jsx` to sum total `unreadCounts`.
* `chats` (`Chat.jsx` pattern, **Requires Composite Index**): Query `where("participants", "array-contains", currentUser.uid)` combined with `orderBy("lastMessageTimestamp", "desc")` requires a Cloud Firestore **Composite Index** (`participants`: Arrays, `lastMessageTimestamp`: Descending). `onSnapshot` listeners in `Chat.jsx` currently omit a second error callback, so missing-index (`failed-precondition`) or permission errors only surface as unhandled console errors.
* `chats/{chatId}/messages`: Query `orderBy("createdAt", "asc")` to display messages chronologically (`onSnapshot` also omits a second error callback).

## 4. Collection Ownership and Schema Security Rules
Aligned with the *Single-Role + Resource Ownership* model in `FSD.md` and `BR-05`, collection-level access boundaries in Cloud Firestore are defined as follows:
* **`users/{uid}`:** Readable by authenticated users for reporter and chat profile initialization, while writes and updates should be restricted to the account owner (`request.auth.uid == uid`).
* **`posts/{postId}`:** Readable by authenticated users; creation must enforce `request.resource.data.userId == request.auth.uid`; resolution (`resolved`) and deletion (`deleteDoc`) must be restricted to the post owner (`resource.data.userId == request.auth.uid`). Privacy note: while `userEmail` remains stored in `posts` readable by authenticated users, it remains technically accessible via direct SDK queries even though `ItemCard.jsx` hides it from the UI per `BR-05`.
* **`chats/{chatId}` and `chats/{chatId}/messages/{messageId}`:** Readable and writable only by users whose UID appears in the parent room's `participants` array.
