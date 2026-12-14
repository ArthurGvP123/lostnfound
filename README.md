# Lost n Found

A community-driven web platform for reporting Lost and Found items, featuring financial reward indicators, multi-photo uploads, real-time multi-criteria filtering, interactive profile photo cropping, and P2P chat with email notification triggers.

* **Live Application:** `https://lostnfound-6983c.web.app`
* **Repository:** `https://github.com/ArthurGvP123/lostnfound`

## About
Lost n Found consolidates lost and found item reports that are otherwise scattered across chat groups and social feeds into a single structured catalog. Users can publish reports with up to 5 item photos, filter active listings in real time, verify ownership privately in P2P chat with photo attachments, and close reports once items are returned.

## Key Features
* **Authentication & Protected Routes:** Email/Password signup and Google Sign-In (`AuthContext`) with all core views guarded by `PrivateRoute`.
* **Dual Reporting (Lost vs Found) & Multi-Photo:** Separate forms for lost items (with an optional reward marker) and found items across 8 categories, uploading 1 to 5 images to Cloudinary.
* **Real-Time Catalog & Multi-Criteria Filtering:** Live Cloud Firestore synchronization (`onSnapshot`) split into `Barang Hilang` and `Ditemukan` tabs with title search and category, location, and incident date filters.
* **Photo Carousel & Self-Post Guard:** Item cards with multi-photo sliders, full detail modals, and self-messaging prevention.
* **Real-Time P2P Chat, Photo Sharing & EmailJS:** Two-panel chatroom supporting text and image messages, optimistic unread clearing + `Navbar` badges, and EmailJS notification triggers.
* **Post Management & Donation Modal:** Manage active and resolved listings (`internal`/`external` attribution), delete posts, and display a 5-second countdown voluntary donation modal upon resolution.
* **Self-Service Profile & 1:1 Avatar Cropping:** Update name and WhatsApp number plus interactive browser-side 1:1 avatar cropping via `react-easy-crop`.

## Tech Stack
* **Frontend:** React 19, Vite 7, React Router DOM v7
* **Styling & UI:** Styled-Components v6, Google Fonts (`Plus Jakarta Sans`)
* **Media & Image Processing:** React Easy Crop v5, Axios, Cloudinary REST API
* **Backend as a Service:** Firebase v12 (Authentication, Cloud Firestore, Firebase Hosting)
* **External Notifications:** EmailJS (`@emailjs/browser`)

## Prerequisites and Environment Configuration
Ensure Node.js (v18 or higher recommended) is installed, then create a `.env` file in the project root with the following placeholders:

```env
VITE_FIREBASE_API_KEY="your-firebase-api-key"
VITE_FIREBASE_AUTH_DOMAIN="your-project.firebaseapp.com"
VITE_FIREBASE_PROJECT_ID="your-project-id"
VITE_FIREBASE_STORAGE_BUCKET="your-project.appspot.com"
VITE_FIREBASE_MESSAGING_SENDER_ID="your-sender-id"
VITE_FIREBASE_APP_ID="your-app-id"
VITE_CLOUDINARY_CLOUD_NAME="your-cloudinary-cloud-name"
VITE_CLOUDINARY_UPLOAD_PRESET="your-unsigned-upload-preset"
```

*(Note: To enable live email alerts on incoming chat messages, replace `SERVICE_ID`, `TEMPLATE_ID`, and `PUBLIC_KEY` in `src/pages/Chat.jsx` with your EmailJS credentials.)*

## Installation and Local Development
```bash
# Clone the repository
git clone https://github.com/ArthurGvP123/lostnfound.git

# Navigate to the project directory
cd lostnfound

# Install dependencies
npm install

# Start the local development server
npm run dev
```

## Available Scripts
```bash
# Build for production (outputs to dist/)
npm run build

# Preview the production build locally
npm run preview

# Run ESLint code checks
npm run lint
```

## Directory Structure
```text
src/
├── assets/         # Master logo assets (.ai, .png) and default avatar (anonim.jpg)
├── components/     # Shared components (Navbar, ItemCard, PrivateRoute)
├── context/        # Global authentication context (AuthContext)
├── pages/          # Application pages (Home, Login, Register, AddPost, ManagePosts, Chat, Profile)
├── utils/          # Image cropping (cropImage) and Cloudinary upload helper (uploadImage)
└── firebase.js     # Firebase Authentication and Cloud Firestore initialization
```

## Documentation
Explore the complete project documentation in the `documentation/` directory for business context, system architecture, data design, and user instructions:
* [BRD (Business Requirements Document)](./documentation/BRD.md): Review business objectives, project scope, stakeholder RACI matrix, and business requirements.
* [PRD (Product Requirements Document)](./documentation/PRD.md): Understand user personas, user stories, prioritized functional requirements, and non-functional standards.
* [BPMN (Business Process Model)](./documentation/BPMN.md): Inspect *As-Is* vs *To-Be* workflows and diagrams for six critical system sub-processes.
* [FSD (Functional Specification Document)](./documentation/FSD.md): Explore the SPA architecture, `PrivateRoute` map, module specifications, error handling, and known limitations.
* [ERD & Data Dictionary](./documentation/ERD.md): Reference the Cloud Firestore schema, collection relationships, denormalization notes, and composite index requirements.
* [API Specification](./documentation/API_Spec.md): Check integration contracts for Cloudinary, EmailJS, Firebase Auth, Cloud Firestore, and non-200 error handling.
* [RTM (Requirements Traceability Matrix)](./documentation/RTM.md): Trace end-to-end alignment across business objectives, requirements, BPMN flows, code modules, and acceptance criteria.
* [User Guide](./documentation/User_Guide.md): Follow step-by-step tutorials and how-to guides for both Lost Reporters and Finders.

## Screenshots

**Home Catalog (Lost Object Market)**

![Lost Object Market](<./documentation/screenshots/Lost Object Market.webp>)

---

**Search Filter Panel (Post Filter)**

![Post Filter](<./documentation/screenshots/Post Filter.webp>)

---

**Item Detail Modal (Post Card)**

![Post Card](<./documentation/screenshots/Post Card.webp>)

---

**Create Report Form (Post Lost Object)**

![Post Lost Object](<./documentation/screenshots/Post Lost Object.webp>)

---

**Real-Time Chatroom**

![Chatroom](./documentation/screenshots/Chatroom.webp)

---

**Manage Posts Dashboard**

![Manage Lost Object Post](<./documentation/screenshots/Manage Lost Object Post.webp>)

---

**Case Resolution Attribution (Post Finished Confirmation)**

![Post Finished Confirmation](<./documentation/screenshots/Post Finished Confirmation.webp>)

---

**Interactive 1:1 Avatar Cropping (Edit Profile Picture)**

![Edit Profile Picture](<./documentation/screenshots/Edit Profile Picture.webp>)
