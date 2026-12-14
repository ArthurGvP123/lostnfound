# Requirements Traceability Matrix (RTM) for Lost n Found

This document maps end-to-end traceability across business objectives (**OBJ**) and business requirements (**BR**) from `BRD.md`, functional requirements (**FR**) in `PRD.md` and `FSD.md`, **BPMN** workflows, code implementation modules, and acceptance criteria (**User Stories in PRD**).

## 1. End-to-End Traceability Matrix

| Objective & Business ID | Functional ID | Requirement Description | BPMN Element | Code Module / Collection | Acceptance Reference | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OBJ-01, OBJ-07, BR-01** | **FR-01** | Manual registration, Email/Password login, Google auto-provisioned login, and `PrivateRoute` guard | Sub-Process 1 (Auth & PrivateRoute) | `AuthContext.jsx`, `Login.jsx`, `Register.jsx`, `PrivateRoute.jsx`, `Firebase Auth`, `users` | **US-01** (`PRD.md`) | Implemented |
| **OBJ-01, OBJ-04, BR-02, BR-03** | **FR-02** | Dual (`lost`/`found`) reporting across 8 categories, reward toggle, and 1-5 Cloudinary photo uploads | Sub-Process 2 (Post & Multi-Upload) | `AddPost.jsx`, `uploadImage.js`, `posts` | **US-02** (`PRD.md`) | Implemented |
| **OBJ-02, OBJ-04, OBJ-07, BR-04, BR-05** | **FR-03** | Real-time home catalog (`status == open`), Lost/Found tabs, `+` FAB, title search, category/location/date filters, `Reset`, carousel, detail modal, and public contact privacy | Sub-Process 3 (Catalog, Filter & Detail Modal) | `Home.jsx`, `ItemCard.jsx`, `posts` | **US-03, US-04** (`PRD.md`) | Implemented |
| **OBJ-03, OBJ-07, BR-05** | **FR-04** | Chat room creation, self-post guard, contact privacy on cards, text/image messaging via Cloudinary, optimistic unread clearing, mobile panel `<= 768px`, and image lightbox | Sub-Process 3 & 4 (Initiation & P2P Chat) | `ItemCard.jsx`, `Chat.jsx`, `uploadImage.js`, `chats/{chatId}/messages` | **US-04, US-05** (`PRD.md`) | Implemented |
| **OBJ-05, BR-06** | **FR-05** | Automated incoming message email notification trigger via EmailJS | Sub-Process 4 (EmailJS Notification) | `Chat.jsx` (`@emailjs/browser`) | **US-05** (`PRD.md`) | Implemented (Needs Active Credentials) |
| **OBJ-06, BR-07** | **FR-06** | Personal post management (3 tabs + manual refresh), post deletion, `resolved` transition (`internal`/`external`), and 5s donation modal | Sub-Process 5 (Post Management & Resolution) | `ManagePosts.jsx`, `posts` | **US-06** (`PRD.md`) | Implemented |
| **OBJ-01, BR-08** | **FR-07** | Profile text editing (name, WhatsApp, `Batal` reset) and interactive 1:1 avatar cropping with `react-easy-crop` | Sub-Process 6 (Profile & 1:1 Avatar Crop) | `Profile.jsx`, `cropImage.js`, `uploadImage.js`, `Firebase Auth`, `users` | **US-07** (`PRD.md`) | Implemented |
| **OBJ-05, BR-01, BR-05** | **FR-08** | Global navigation (`LOSTNFOUND` logo, click-outside dropdown), real-time `unreadCount` badge (`9+`), and logout confirmation modal | Sub-Process 1 & 4 (Navigation & Unread Badge) | `Navbar.jsx`, `chats`, `AuthContext.jsx` | **US-08** (`PRD.md`) | Implemented |

## 2. Traceability Coverage Summary
* **Total Business Objectives (`OBJ`):** 7 (`OBJ-01` to `OBJ-07`), all mapped to business requirements and features.
* **Total Business Requirements (`BR`):** 8 (`BR-01` to `BR-08`), 100% covered.
* **Total Functional Requirements (`FR`):** 8 (`FR-01` to `FR-08`), all linked to code modules and `PRD.md` user stories.
* **Total User Stories (`US`):** 8 (`US-01` to `US-08`) plus `4` user personas (`Persona 1` to `Persona 4`) in `PRD.md`, all mapped to actual implementation.
* **Total Non-Functional Requirements (`NFR`):** 13 non-functional standards in `PRD.md`, verified against `FSD.md` architecture and `API_Spec.md` contracts.
* **Route & Critical BPMN Sub-Process Coverage (`FSD` & `BPMN`):** 7 defined routes (`5` guarded by `PrivateRoute`, `2` public without reverse guard) and all 6 critical `BPMN` sub-processes map to implemented modules.

### Traceability Caveats
* **EmailJS Placeholder Configuration (`FR-05`):** The `emailjs.send` trigger for `BR-06` is wired in `Chat.jsx`, but `SERVICE_ID`, `TEMPLATE_ID`, and `PUBLIC_KEY` remain placeholder strings (`service_xxxx`, `template_xxxx`, `user_xxxx`) rather than `.env` variables.
* **`posts.userEmail` Storage vs UI Contact Privacy (`OBJ-07`, `BR-05`, `FR-03`, `FR-04`):** The `ItemCard.jsx` UI hides personal contacts per `BR-05`, yet `AddPost.jsx` still stores `userEmail` in `posts` documents and `ItemCard.jsx` reads `item.userEmail` instead of `otherUserData.email` when populating `chats.userInfo`.
* **Missing Auth `displayName` on Email Signup (`FR-01`, `FR-05`):** Because `register()` in `AuthContext.jsx` does not call `updateProfile`, `currentUser.displayName` remains `null` until profile save in `/profile`, causing `emailjs.send` `from_name` to fall back to `"Seseorang"`.
* **Title-Only Search & No Auto-Selected Chat Room (`FR-03`, `FR-04`):** `searchKeywords` is stored in `posts` during creation (`AddPost.jsx`), yet `Home.jsx` search currently matches `item.title` only, and clicking **Hubungi** in `ItemCard.jsx` navigates to `/chat` without pre-selecting `activeChat`.
* **Cropping Limited to Profile Avatars (`FR-02`, `FR-07`):** Interactive 1:1 cropping (`react-easy-crop`) applies solely to profile photos (`Profile.jsx`), while post photos (`AddPost.jsx`) and chat attachments (`Chat.jsx`) upload raw selected files to Cloudinary.
* **Routing Gaps & Listener Error Handling (`FR-01`, `FR-04`, `FR-08`):** `App.jsx` lacks a `path="*"` fallback route, `/login` and `/register` lack reverse auth guards, and `onSnapshot` listeners in `Chat.jsx` and `Navbar.jsx` omit error callbacks.
