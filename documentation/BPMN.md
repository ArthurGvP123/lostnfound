# Business Process Model (BPMN) for Lost n Found

This document compares the lost-and-found reporting workflow before system adoption (**As-Is**) and after implementing **Lost n Found** (**To-Be**), and maps six critical system sub-processes.

## 1. As-Is Process (Conventional Reporting)
In the conventional workflow, item owners and finders post announcements across fragmented chat groups and social feeds without structured filters, often exposing personal phone numbers in public posts.

```mermaid
flowchart LR
    A["Owner Loses or Citizen Finds Item"] --> B["Post Announcement in Chat Groups or Social Media"]
    B --> C["Posts Get Buried by Newer Messages"]
    C --> D["Cannot Filter by Category, Location, or Date"]
    D --> E["Personal Contact Exposed or Coordination Lost"]
    E -. "Low Recovery Rate" .-> A
```

### Key As-Is Bottlenecks
* **Fragmented and Buried Information:** No clear separation between lost and found items or tracking of whether an item has been returned.
* **Lack of Structured Filtering:** Searching by incident date, neighborhood, or item category requires manual scrolling.
* **Privacy Exposure and Weak Verification:** Reporters must share phone numbers publicly or lack a private channel to request ownership proof photos.

## 2. To-Be Process (End-to-End Lost n Found Workflow)
With Lost n Found, all core routes are guarded by `PrivateRoute`, active `open` reports are consolidated in a real-time catalog with public contact privacy (`BR-05`), multi-criteria filters with `Reset` controls, photo-enabled P2P chat with EmailJS triggers, self-service profile and 1:1 avatar cropping (`/profile`), and structured `resolved` case closure.

```mermaid
flowchart TD
    subgraph Reporter ["Reporter (Lost or Found)"]
        R1["Register / Login via PrivateRoute (Email or Google)"] --> R2["Create Lost/Found Post + Max 5 Photos (AddPost)"]
        R2 --> R3["Monitor and Refresh in Manage Posts"]
        R3 --> R4["Mark Resolved and Record Finder (internal/external)"]
        R1 --> R5["Manage Profile and 1:1 Avatar Crop (Profile)"]
    end

    subgraph System ["Lost n Found System (React + Firebase + Cloudinary)"]
        S1["Save and Update Profile in Firestore (users) and Auth"]
        S2["Upload Photos to Cloudinary and Save Post (status: open)"]
        S3["Sync Real-Time Catalog (onSnapshot)"]
        S4["Manage P2P Chat, unreadCounts and EmailJS"]
        S5["Update Status to resolved and Show Donation Modal"]
    end

    subgraph Seeker ["Searcher / Counterparty"]
        P1["Login via PrivateRoute and Open Home (/)"] --> P2["Filter / Reset (Tab, Title, Category, Location, Date) and Detail Modal (Contact Privacy)"]
        P2 --> P3["Click Hubungi (Self-Post Guard)"]
        P3 --> P4["Real-Time Text / Photo Proof Chat"]
    end

    R1 --> S1
    R5 --> S1
    P1 --> S1
    R2 --> S2
    S2 --> S3
    S3 --> P2
    P3 --> S4
    P4 <--> S4
    S4 <--> R3
    R4 --> S5
```

## 3. Critical Sub-Process 1: Authentication, PrivateRoute Protection, and Sign-Out
The diagram below maps the `AuthContext` anti-flicker wait (`!loading`), `PrivateRoute` session check, manual email registration (`/register`), Email/Google login (`/login`, without reverse guard), and the sign-out confirmation flow (`Navbar.jsx`).

```mermaid
flowchart TD
    Start["User Accesses Protected Route (/ , /add-post , /chat , /manage-posts , /profile)"] --> WaitAuth["AuthContext Waits for onAuthStateChanged (!loading)"]
    WaitAuth --> CheckAuth{"currentUser Active?"}
    CheckAuth -- "Yes" --> Allow["Render Target Page"]
    Allow --> LogoutClick["User Clicks Keluar in Navbar"]
    LogoutClick --> LogoutModal["Logout Confirmation Modal (showLogoutModal)"]
    LogoutModal -- "Ya, Keluar" --> SignOut["signOut(auth) -> Navigate to /login"]
    CheckAuth -- "No" --> RedirectLogin["Redirect to /login"]
    RedirectLogin --> Method{"Select Auth Method"}
    Method -- "Email Register (/register)" --> RegEmail["createUserWithEmailAndPassword"]
    RegEmail --> SaveLocal["setDoc users/{uid} (authProvider: local, Auth displayName null)"]
    SaveLocal --> Home["Navigate to /"]
    Method -- "Email Login (/login)" --> SignInEmail["signInWithEmailAndPassword"]
    SignInEmail --> Home
    Method -- "Google Sign-In (/login)" --> SignInGoogle["signInWithPopup (GoogleAuthProvider)"]
    SignInGoogle --> CheckDoc{"Does users/{uid} Exist?"}
    CheckDoc -- "Yes" --> Home
    CheckDoc -- "No" --> SaveGoogle["setDoc users/{uid} (authProvider: google)"]
    SaveGoogle --> Home
```

## 4. Critical Sub-Process 2: Post Creation and Cloudinary Multi-Upload
The diagram below maps `lost`/`found` selection, 1-to-5 photo management (`+ Tambah Foto Lain` and thumbnail removal `✕`), floating back cancellation (`BackFab`), parallel Cloudinary uploads, and Firestore persistence.

```mermaid
flowchart TD
    A1["User Opens /add-post"] --> CancelCheck{"Click Floating Back Button (BackFab)?"}
    CancelCheck -- "Yes" --> BackPrev["navigate(-1) or /"]
    CancelCheck -- "No" --> A2["Select Post Type (Lost vs Found)"]
    A2 --> A3["Select Item Photos (1 to 5 Files, + Tambah Foto Lain / Remove)"]
    A3 --> CheckMax{"Total Files > 5?"}
    CheckMax -- "Yes" --> AlertMax["Show Alert Max 5 Photos"]
    CheckMax -- "No" --> FillForm["Fill Title, Category, Date, Location, Description and Reward (lost only)"]
    FillForm --> Submit["Click Publish"]
    Submit --> ValidForm{"Required Fields Filled and >= 1 Photo?"}
    ValidForm -- "No" --> AlertReq["Show Validation Alert and Abort"]
    ValidForm -- "Yes" --> UploadAll["Promise.all(uploadToCloudinary) for All Selected Files"]
    UploadAll --> CheckUpload{"All Uploads Succeeded?"}
    CheckUpload -- "No" --> AlertErr["Catch Error and Show Alert (Abort Save)"]
    CheckUpload -- "Yes" --> FetchUser["Fetch userName and userPhoto from users/{uid}"]
    FetchUser --> SavePost["addDoc to posts Collection (status: open, userEmail, searchKeywords)"]
    SavePost --> Toast["Show Success Toast and Redirect (-1 or /)"]
```

## 5. Critical Sub-Process 3: Real-Time Catalog, Filtering, and Chat Initiation (Self-Post Guard)
The diagram below maps client-side filtering and `resetFilters()` in `Home.jsx` along with public contact privacy (`BR-05`), self-post guarding, and chat room initialization in `ItemCard.jsx`.

```mermaid
flowchart TD
    H1["onSnapshot Listener on posts (orderBy createdAt desc)"] --> H2["Filter: status == open, type == activeTab, title, category, location, date"]
    H2 --> HReset{"Empty Results / Click Reset?"}
    HReset -- "Reset / Clear Filters" --> H2Reset["resetFilters() Clear Filters and searchTerm"]
    H2Reset --> H2
    HReset -- "Select Item" --> H3["User Clicks Card (Hover Carousel) / Opens Detail Modal (Contact Privacy)"]
    H3 --> H4["Close Modal (X / Backdrop) or Click Hubungi"]
    H4 --> GuardSelf{"currentUser.uid == item.userId?"}
    GuardSelf -- "Yes" --> SelfModal["Show Own Post Restriction Modal"]
    GuardSelf -- "No" --> QueryChat["Query chats where participants array-contains currentUser.uid"]
    QueryChat --> ExistChat{"Existing Room with item.userId Found?"}
    ExistChat -- "Yes" --> GoChat["Navigate to /chat (Pick Room Manually in Sidebar)"]
    ExistChat -- "No" --> FetchParties["Fetch Both User Profiles from users/{uid} (email from item.userEmail)"]
    FetchParties --> CreateChat["addDoc to chats Collection (userInfo, unreadCounts: 0)"]
    CreateChat --> GoChat
```

## 6. Critical Sub-Process 4: Real-Time P2P Chat, Unread Counter, and EmailJS
The diagram below maps mobile layout switching (`<= 768px`), optimistic unread clearing, text/image messaging (with `uploading` lock and `ImageModal` lightbox), sequential Firestore writes without `writeBatch`, and non-blocking EmailJS triggers in `Chat.jsx`.

```mermaid
flowchart TD
    C1["User Selects Chat in Sidebar (/chat)"] --> CMob["Viewport <= 768px: Hide Sidebar and Show Full-Screen ChatWindow + Back Button"]
    CMob --> C2{"unreadCount > 0?"}
    C2 -- "Yes" --> C3["Optimistic Local State (unreadCount = 0) + updateDoc unreadCounts.{uid} = 0"]
    C2 -- "No" --> C4["onSnapshot messages Sub-Collection (orderBy createdAt asc) + ImageModal Lightbox"]
    C3 --> C4
    C4 --> C5{"Message Type?"}
    C5 -- "Text" --> SendMsg["addDoc to chats/{chatId}/messages (type: text)"]
    C5 -- "Image" --> LockInp["Lock Input (Mengupload gambar...) and uploadToCloudinary(file)"]
    LockInp --> CheckImg{"Upload Succeeded?"}
    CheckImg -- "No" --> AlertImg["Show Upload Failed Alert and Unlock Input"]
    CheckImg -- "Yes" --> SendImg["addDoc to chats/{chatId}/messages (type: image)"]
    SendMsg --> UpdateParent["Sequential without writeBatch: updateDoc chats/{chatId} (lastMessage, unreadCounts.{other} + 1)"]
    SendImg --> UpdateParent
    UpdateParent --> CheckEmail{"otherUser.email Present?"}
    CheckEmail -- "Yes" --> CallEmailJS["emailjs.send(...) + Non-Blocking .catch() Console Log"]
    CheckEmail -- "No" --> DoneChat["Done and Sync Navbar Badge in Real Time (9+ Cap)"]
    CallEmailJS --> DoneChat
```

## 7. Critical Sub-Process 5: Post Management, Case Resolution, and Donation Modal
The diagram below maps user-owned post loading in `ManagePosts.jsx` (including manual refresh), deletion, `resolved` status updates, and the 5-second countdown donation modal with clipboard copy.

```mermaid
flowchart TD
    M1["Open /manage-posts -> getDocs where userId == uid + JS Desc Sort"] --> MRef["Render 3 Tabs (Lost / Found / Resolved) and Manual Refresh Button"]
    MRef --> M3{"Select Post Action"}
    M3 -- "Delete" --> DelModal["Delete Confirmation Modal"]
    DelModal -- "Confirm" --> DelDoc["deleteDoc posts/{id} -> fetchPosts()"]
    M3 -- "Resolve" --> ResModal["Finder Attribution Modal"]
    ResModal --> Choice{"Select Finder Source"}
    Choice -- "Lost n Found User" --> UpdInt["updateDoc: status = resolved, foundBy = internal, resolvedAt"]
    Choice -- "External / Self-Found" --> UpdExt["updateDoc: status = resolved, foundBy = external, resolvedAt"]
    UpdInt --> DonModal["Show Donation Modal (BCA & ShopeePay Clipboard Copy) + 5s Countdown"]
    UpdExt --> DonModal
    DonModal --> Timer{"countdown == 0?"}
    Timer -- "No" --> Timer
    Timer -- "Yes" --> EnableClose["Enable Close Button and Refresh List"]
```

## 8. Critical Sub-Process 6: Profile Update and 1:1 Avatar Cropping
The diagram below maps profile text updates (including `Batal` cancel and read-only email) and interactive 1:1 image cropping with `react-easy-crop` and HTML5 Canvas in `Profile.jsx`.

```mermaid
flowchart TD
    P1["Open /profile -> Load users/{uid} (Read-Only Email)"] --> P2{"Select Profile Action"}
    P2 -- "Edit Text" --> P3["Update Name and WhatsApp"]
    P3 --> PCancel{"Save or Cancel?"}
    PCancel -- "Batal" --> PReset["Restore editForm to Original Values"]
    PCancel -- "Save" --> P4{"Name Non-Empty?"}
    P4 -- "No" --> PAlert["Alert Name Cannot Be Empty"]
    P4 -- "Yes" --> PSave["updateDoc users/{uid} + updateProfile Auth displayName + Toast (3s)"]
    P2 -- "Manage Photo" --> HasPhoto{"Custom Photo Exists?"}
    HasPhoto -- "Yes" --> PhotoMenu{"Choose Replace or Delete"}
    HasPhoto -- "No" --> PickFile["Pick Image File from Device"]
    PhotoMenu -- "Replace" --> PickFile
    PhotoMenu -- "Delete" --> DelPhotoModal["Confirm Delete -> Reset photoURL = '' in Auth & Firestore"]
    PickFile --> OpenCrop["Open React Easy Crop Modal (1:1 Aspect)"]
    OpenCrop --> CropBlob["getCroppedImg (HTML5 Canvas -> JPEG Blob)"]
    CropBlob --> UploadAvatar["uploadToCloudinary(blob)"]
    UploadAvatar --> CheckAv{"Upload Succeeded?"}
    CheckAv -- "No" --> AlertAv["Show Image Processing Failed Alert"]
    CheckAv -- "Yes" --> SaveAvatar["updateProfile Auth photoURL + updateDoc users/{uid} + Toast (3s)"]
```

## 9. Process Improvement Summary (As-Is to To-Be)
| Process Aspect | As-Is Condition | To-Be Condition (Lost n Found) |
| :--- | :--- | :--- |
| **Onboarding & Identity Management** | Scattered posts without structured accounts | `PrivateRoute`-protected auth (Email & Google Sign-In), self-service profile editing, and 1:1 browser avatar cropping |
| **Report Centralization** | Scattered across chat groups and social media feeds | Consolidated in one real-time catalog with `Barang Hilang` and `Ditemukan` tabs |
| **Search & Filtering** | Manual scrolling through long chat histories | Instant title search, category/location/date filters, plus `Reset` and `Hapus semua filter` actions |
| **Reward Signaling** | Reward promises buried in plain text | Visual `Ada Imbalan` / `Tersedia Imbalan` tags dedicated to lost (`lost`) item reports |
| **Visual Item Proof** | Limited or compressed in messaging apps | Up to 5 high-resolution Cloudinary photos with card hover carousels and detail modals |
| **Contact Privacy & Verification** | Personal phone numbers exposed publicly | Private P2P chat supporting proof photo attachments, hidden phone/email on public cards, and self-post guards |
| **Message Awareness** | Important replies easily missed | Real-time Navbar `unreadCount` badge (`9+`), optimistic read clearing, and EmailJS triggers |
| **Resolution Tracking** | Old posts remain visible after recovery | Marking posts `resolved` removes them from the active home feed |
| **Finder Attribution & Sustainability** | No record of platform impact upon item return | Records finder attribution (`internal` vs `external`) alongside a voluntary donation modal (BCA/ShopeePay) |
