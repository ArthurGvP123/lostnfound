# Product Requirements Document (PRD) for Lost n Found

This document outlines the product vision, user personas, user stories, functional requirements, and non-functional standards for the **Lost n Found** web application.

## 1. Document Information
* **Product Name:** Lost n Found
* **Release Version:** 1.0 (Production Live)
* **Primary Tech Stack:** React 19, Vite 7, React Router DOM v7, Styled-Components v6, React Easy Crop v5, Axios, EmailJS, Firebase v12 (Auth, Cloud Firestore, Hosting), Cloudinary
* **Related Documents:** `BRD.md`, `BPMN.md`, `FSD.md`, `ERD.md`, `API_Spec.md`, `RTM.md`

## 2. Background and Problem Statement
Lost and found announcements posted on social media or neighborhood chat groups are poorly indexed, hard to filter by date or location, and force users to expose personal phone numbers publicly. Lost n Found resolves these gaps with a centralized real-time catalog, multi-criteria filters, and private P2P messaging.

## 3. User Personas
* **Persona 1 (Lost Item Owner / *Lost Reporter*):** An individual who lost valuables (wallet, electronics, documents, keys, pets, or vehicle) and needs to publish identifying photos and an optional reward flag quickly while checking the `Ditemukan` tab.
* **Persona 2 (Item Finder / *Found Reporter*):** A community member or venue staff who finds a misplaced item on location via mobile or desktop, and wants to post it quickly and verify claimants privately through text and photo chat.
* **Persona 3 (Active Post Manager):** A user managing multiple active and resolved posts who relies on categorized post tabs, self-service profile updates, and real-time unread message badges.
* **Persona 4 (First-Time / Unauthenticated Visitor):** A new visitor redirected automatically to `/login` by `PrivateRoute` who must complete manual registration (`/register`) or one-click Google Sign-In before browsing listings or contacting reporters.

## 4. User Stories and Acceptance Criteria

### US-01: User Authentication and Registration
As a new or returning user, I want to register with my personal details or sign in via Email or Google so I can access all reporting and chat features.
* `/register` validates `name`, `phone`, `email`, and `password` (minimum 6 characters) before creating a Firebase Auth user and `users/{uid}` document.
* `/login` supports Email/Password and Google Sign-In (`signInWithPopup`), automatically creating a `users/{uid}` document for first-time Google users.
* Submit and Google buttons are disabled during active authentication requests (`loading` state) to prevent duplicate submissions, while `/login` and `/register` have no reverse guard for already signed-in users.
* Unauthenticated visitors accessing `/`, `/add-post`, `/manage-posts`, `/chat`, or `/profile` are redirected to `/login` by `PrivateRoute`.

### US-02: Dual Report Creation and Multi-Photo Upload
As an item owner or finder, I want to choose between Lost and Found report types, enter item details, and upload multiple photos so the community can accurately recognize the item.
* Users toggle between `Barang Hilang` (`lost`) and `Barang Ditemukan` (`found`), with the `Tawarkan Imbalan?` checkbox rendered only in `lost` mode.
* Users must provide title, category (from 8 options), date, location, description, and upload 1 to 5 images to Cloudinary (using `+ Tambah Foto Lain` until 5 photos are reached).
* Uploaded previews can be inspected and selectively removed before submission, a floating **Kembali** button cancels back to the previous page, and the report is stored with `status: "open"` and `searchKeywords`.

### US-03: Real-Time Catalog Browsing, Search, and Filtering
As a user searching for or matching an item, I want to browse active reports in real time and filter them by tab, keyword, category, location, and date to locate relevant posts quickly.
* Home (`/`) subscribes to `posts` via `onSnapshot`, shows only `status === 'open'` entries, splits them into `Barang Hilang` (`lost`) and `Ditemukan` (`found`) tabs, and exposes a floating `+` button to `/add-post`.
* Users can search by item title (`searchTerm`) and open the filter panel to narrow by category, location, and date (`YYYY-MM-DD`), with `Reset` and `Hapus semua filter` actions.

### US-04: Item Details and Contacting Reporters
As a user who spots a matching listing, I want to inspect all photos and details and start a conversation with the reporter to confirm ownership.
* `ItemCard` displays an image carousel when multiple photos exist, a `HILANG`/`DITEMUKAN` badge, location, formatted date, and an `Ada Imbalan` tag when `reward` is true.
* Clicking a card opens a detail modal showing full description, reporter name/avatar, `Tersedia Imbalan` (if offered), and the `Hubungi` button, while omitting the reporter's personal WhatsApp number and email address (aligned with `BR-05`). The modal closes via `✕` or clicking the backdrop.
* Clicking `Hubungi` on one's own post (`currentUser.uid === item.userId`) displays a self-post alert (`Postingan Anda Sendiri`); for other users' posts, it finds or creates a `chats` document and navigates to `/chat`.

### US-05: Real-Time P2P Chat, Photo Attachments, and Notifications
As an item owner or finder, I want to exchange text messages and proof photos in real time while seeing unread indicators and triggering email notifications so coordination is fast and reliable.
* `/chat` lists conversations sorted by `lastMessageTimestamp` descending, highlights rooms with unread messages, and displays empty states (`Belum ada percakapan.` or `Pilih percakapan`) when empty or unselected.
* Selecting a conversation immediately clears its unread count in local UI state (optimistic update) and resets `unreadCounts.{uid}` in Firestore. On mobile viewports (`<= 768px`), selecting a room switches from the sidebar to a full-screen chat panel featuring a `←` back button.
* Users send text or Cloudinary image messages (temporarily locking the input with `Mengupload gambar...` during upload, with full-screen preview on image click), atomically increment `unreadCounts` for the recipient (`increment(1)`), and trigger `emailjs.send`.

### US-06: Post Management, Deletion, and Case Resolution
As a reporter, I want to manage my posts, remove mistakes, and mark items returned once resolved so the public feed stays accurate.
* `/manage-posts` displays posts owned by `currentUser.uid` across three tabs (`Barang Hilang`, `Ditemukan`, `Selesai`) with item counts and a manual refresh button.
* Users can delete a post after modal confirmation, or click `Selesai` to record whether the item was found by `Pengguna Lost N Found` (`internal`) or `Pihak Luar / Ditemukan Sendiri` (`external`), updating `status` to `resolved`.
* Resolving a post opens a voluntary donation modal (copyable BCA and ShopeePay numbers) with a 5-second countdown before closing.

### US-07: Self-Service Profile and Interactive 1:1 Avatar Cropping
As a registered user, I want to update my name, WhatsApp number, and 1:1 cropped profile picture so my contact details remain accurate across posts and chats.
* `/profile` displays name, read-only email, and WhatsApp number, saving edits to both Firestore `users/{uid}` and Firebase Auth `displayName` (or clicking `Batal` to restore original values).
* Clicking the photo edit button opens file selection (or a `Ganti Foto` / `Hapus` menu if a custom photo exists) and launches a 1:1 `react-easy-crop` modal backed by Canvas export and Cloudinary upload.

### US-08: Global Navigation, Unread Badges, and Logout Confirmation
As an application user, I want consistent navigation access, global unread message indicators, and a safe logout confirmation dialog.
* `Navbar` displays the **LOSTNFOUND** brand link back to `/`, a real-time unread chat badge (capped at `9+` on the icon), and a dropdown menu (automatically closing on outside click) linking to `Beranda`, `Kelola Post`, `Chat`, `Profil Saya`, and `Keluar`.
* Clicking `Keluar` opens a confirmation modal before executing `signOut(auth)` and redirecting to `/login`.

## 5. Key Functional Requirements (MoSCoW Prioritization)
| ID | Requirement Name | Priority | Business Source |
| :--- | :--- | :--- | :--- |
| **FR-01** | Email/Password & Google Sign-In Auth and `PrivateRoute` Guard | Must Have | BR-01 |
| **FR-02** | Dual (`lost`/`found`) Post Creation, Reward Toggle, and Multi-Upload Cloudinary | Must Have | BR-02, BR-03 |
| **FR-03** | Real-Time Catalog, Title Search, Multi-Criteria Filters, Carousel & Detail Modal | Must Have | BR-04 |
| **FR-04** | Chat Initiation, Self-Post Guard, Text/Image Chat, & Optimistic Unread Counter | Must Have | BR-05 |
| **FR-05** | Automated Incoming Message Email Notification Trigger via EmailJS | Should Have | BR-06 |
| **FR-06** | Post Management Dashboard, Case Resolution (`internal`/`external`), & Donation Modal | Must Have | BR-07 |
| **FR-07** | Self-Service Profile Editing & Interactive 1:1 Avatar Cropping | Should Have | BR-08 |
| **FR-08** | Global Navigation, Real-Time Unread Badge, & Logout Confirmation Modal | Should Have | BR-01, BR-05 |

## 6. Non-Functional Requirements (NFR)
* **UI Performance:** Built as a Single Page Application (SPA) with React 19 and Vite 7 for instant client-side transitions.
* **Responsiveness:** All views (including two-panel layouts on `Login`, `Register`, and `Chat`, `Home` grids, and `ItemCard` modals) adapt across mobile (`< 768px`) and desktop (`>= 768px`) viewports.
* **Session Persistence and Anti-Flicker Guard:** Authentication persists across page reloads via Firebase Authentication (`onAuthStateChanged`), while `AuthContext` withholds child route rendering (`!loading && children`) until initial session resolution completes.
* **Real-Time Synchronization:** Feed listings in `Home.jsx`, `unreadCount` badges in `Navbar.jsx`, and conversation/message lists in `Chat.jsx` sync instantaneously via Cloud Firestore `onSnapshot` listeners.
* **Optimistic UI and Feedback:** Selecting an unread chat clears the badge immediately in local state before Firestore confirmation, alongside toast notifications in `AddPost.jsx` and `Profile.jsx` (auto-dismissing after `3000ms`) and loading spinners.
* **Media Write Integrity and Client Image Processing:** Multi-photo uploads in `AddPost.jsx` run concurrently (`Promise.all`) on an all-or-nothing basis capped at 5 images (if any Cloudinary upload fails, no `posts` record is written); 1:1 avatar cropping in `cropImage.js` executes client-side via HTML5 Canvas (`image/jpeg`, quality `1`).
* **External Notification Resilience:** `emailjs.send` executes asynchronously with a `.catch()` handler so EmailJS failures or quota errors never block chat message persistence in Cloud Firestore.
* **Client Security, Contact Privacy, and Route Guarding:** Core routes are guarded by `PrivateRoute`, registration enforces a 6-character minimum password, `ItemCard.jsx` blocks self-messaging, personal WhatsApp numbers and email addresses are omitted from public cards and detail modals (`BR-05`), and data isolation relies on *Firestore Security Rules*.
* **Query Scalability and Firestore Indexing:** `ManagePosts.jsx` sorts user posts client-side to avoid composite index dependencies, `Chat.jsx` requires a Firestore *Composite Index* (`participants` + `lastMessageTimestamp`), and `Home.jsx` loads all `posts` into client memory without pagination.
* **Fallback Asset Reliability and CDN Dependencies:** Avatars fall back to the local asset (`anonim.jpg`) via `onError` handlers, while missing item/reporter thumbnails rely on `via.placeholder.com` and `Plus Jakarta Sans` loads from the Google Fonts CDN.
* **Indonesian Localization:** All UI copy, 8 item categories, and date formatting (`id-ID`) are presented in Indonesian (note: `index.html` retains `lang="en"` on the root HTML tag).
* **Configuration Hygiene:** Firebase and Cloudinary credentials are loaded via `VITE_*` environment variables (`src/firebase.js`, `src/utils/uploadImage.js`) without committing secrets (note: `EmailJS` constants in `Chat.jsx` currently remain hardcoded placeholders rather than `VITE_*` variables).
* **Hosting Availability:** Deployed on Firebase Hosting with HTTPS and SPA rewrite rules (`"source": "**"`, `"destination": "/index.html"`) in `firebase.json`.
