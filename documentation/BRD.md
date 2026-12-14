# Business Requirements Document (BRD) for Lost n Found

This document defines the business objectives, public lost-item reporting pain points, project scope, stakeholder analysis, and core business requirements for the **Lost n Found** community platform.

## 1. Document Control and Metadata
* **Project Name:** Lost n Found (Community Lost and Found Reporting Platform)
* **Document Version:** 1.0
* **Status:** Approved (Aligned with Production Release)
* **Initial Development Period:** December 05, 2025 to December 07, 2025
* **Production URL:** `https://lostnfound-6983c.web.app`
* **Source Repository:** `https://github.com/ArthurGvP123/lostnfound`

## 2. Executive Summary
Information about lost or found belongings in public spaces is often scattered across chat groups and social media feeds, where posts quickly get buried. Item owners struggle to filter reports by category, location, or incident date, while finders lack a private channel to verify ownership without exposing personal contact numbers publicly.

**Lost n Found** is a community web platform that centralizes lost (`lost`) and found (`found`) reports in a single structured catalog. It provides multi-photo uploads, financial reward indicators, real-time multi-criteria filtering, P2P chat with proof-of-ownership photo attachments and email notification triggers, and post lifecycle resolution tracking.

## 3. Business Objectives and Success Metrics
| Objective ID | Business Objective | Success Indicator |
| :--- | :--- | :--- |
| **OBJ-01** | Centralize lost and found item reports in one platform | Users publish `lost` and `found` reports with category, location, date, description, and photos |
| **OBJ-02** | Speed up discovery of matching item reports | Active listings support title keyword search and combined category, location, and date filtering |
| **OBJ-03** | Enable safe ownership verification | Real-time P2P chat allows reporters and finders to exchange text messages and proof photos privately |
| **OBJ-04** | Encourage community participation in returning items | Lost item reporters can enable a reward flag displayed prominently on cards and detail modals |
| **OBJ-05** | Reduce missed coordination messages | The navigation bar shows real-time unread message counts and triggers EmailJS alerts on new messages |
| **OBJ-06** | Track successful item recoveries | Post owners can mark reports `resolved`, record finder attribution (`internal`/`external`), and review completed posts |
| **OBJ-07** | Accelerate onboarding and protect user contact privacy | Users can sign in quickly via Google Sign-In and coordinate through internal chat without exposing WhatsApp numbers or email addresses on public listings |

## 4. Project Scope

### In-Scope
* User registration and authentication via Email/Password and Google Sign-In, with all core application routes protected by `PrivateRoute`.
* Dual post creation (`lost` and `found`) across 8 categories with 1 to 5 Cloudinary photo uploads and an optional reward flag for `lost` items.
* Real-time home catalog separating `Barang Hilang` and `Ditemukan` tabs, with title search, category/location/date filters, and detail modals featuring photo carousels.
* Two-way real-time P2P chat supporting Cloudinary image attachments, per-user unread counters (`unreadCounts`) with Navbar badges, self-post contact guards, and EmailJS notification triggers.
* User post management (viewing active and resolved tabs, deleting reports, and marking cases `resolved` with `internal`/`external` attribution and a voluntary donation modal).
* Self-service profile management (editing name, WhatsApp number, and 1:1 browser-cropped profile photos).

### Out-of-Scope
* Anonymous catalog browsing for unauthenticated visitors (all non-auth routes require login via `PrivateRoute`).
* Advanced account recovery and security controls (forgot/reset password, in-app password change, email verification, and self-service account deletion).
* Integrated payment gateways or escrow handling for rewards or donations (reward and donation transfers occur outside the app).
* Structured monetary reward input fields (rewards in v1.0 are limited to a boolean indicator).
* Editing existing post text or photos after publication (in v1.0, owners can only mark posts resolved or delete them).
* Full-text description search, standardized administrative region selectors or GPS map pinning, and server-side pagination.
* Chat moderation tools (user blocking, abuse reporting, message/room deletion) and browser push notifications (FCM).
* Centralized admin moderation panels, government ID verification, or formal dispute arbitration.
* Native mobile apps (Android/iOS).

## 5. Stakeholder Analysis and RACI Matrix
| Role | Actor Description | Core System Responsibilities |
| :--- | :--- | :--- |
| **Lost Reporter** | Individual who lost a personal belonging | Register/log in, publish loss details with photos and optional reward, monitor found listings, verify via chat, mark cases resolved |
| **Found Reporter** | Community member who found a misplaced item | Register/log in, publish found item details, verify claimant ownership via chat and photos, mark cases resolved |
| **Developer & System Owner** | Fullstack WebApp Developer / System Owner | Maintain Firebase, Cloudinary, EmailJS, and Firebase Hosting production infrastructure |

### Core Activity RACI Matrix
| Activity | Lost Reporter | Found Reporter | Developer / System Owner |
| :--- | :---: | :---: | :---: |
| Publishing Lost Reports & Rewards | R, A | I | C |
| Publishing Found Reports | I | R, A | C |
| Ownership Verification via Chat & Photos | R | R, A | I |
| Case Resolution (`resolved`) | R, A | R, A | I |
| Infrastructure & Security Maintenance | I | I | R, A |

*(Legend: R = Responsible, A = Accountable, C = Consulted, I = Informed)*

## 6. Business Requirements
* **BR-01 (Authentication and Access Protection):** The system must require users to sign in via Email/Password or Google Sign-In before accessing the catalog, report submission, chat, post management, or profile pages.
* **BR-02 (Dual Lost and Found Reporting):** The system must separate lost and found reports across 8 standardized categories and provide a reward offer toggle specifically for lost item reports.
* **BR-03 (Multi-Photo Item Documentation):** Every report must include at least 1 and up to 5 item photos stored in cloud media storage so physical traits can be visually inspected.
* **BR-04 (Real-Time Active Listing Search and Filtering):** Users must be able to browse active (`open`) reports in real time, split by `lost` and `found`, and filter by title, category, location, and incident date.
* **BR-05 (Real-Time P2P Communication, Proof Attachments, and Contact Privacy):** The system must provide direct two-way messaging supporting text and photo attachments, track unread counts, prevent users from messaging their own posts, and protect user privacy by omitting personal phone numbers (`phone`) and email addresses from public item cards and detail modals.
* **BR-06 (Incoming Message Email Notifications):** The system must support triggering automated email notifications to the recipient whenever a new chat message is sent.
* **BR-07 (Report Lifecycle Management and Voluntary Donations):** Reporters must be able to review their own posts, delete entries, mark items returned (`resolved`) with internal or external finder attribution, and view voluntary platform donation details.
* **BR-08 (Self-Service Profile and Avatar Cropping):** Users must be able to update their display name, WhatsApp number, and 1:1 cropped profile photo independently.

## 7. Business Constraints and Assumptions
* **Verification and Handover Assumption:** Ownership validation, physical handover arrangements, and reward settlements are agreed upon directly between users via chat.
* **Self-Declared Accounts and Unmoderated Listings Constraint:** Account registration and post publishing are self-declared without government ID checks or pre-publication admin moderation, placing trust on community honesty and verification inside P2P chat.
* **Non-Escrow and Voluntary Donation Constraint:** The platform does not process payments or hold funds; BCA and ShopeePay numbers shown in the donation modal are strictly voluntary and handled externally.
* **Boolean-Only Reward Indicator Constraint:** The reward option is a yes/no boolean flag (`reward: true/false`) without a structured currency amount, so reward values are not recorded or legally enforced by the system.
* **Post-Publication Edit Constraint:** In v1.0, published posts cannot be edited in place; owners either mark them `resolved` or delete them.
* **Free-Text Location Constraint:** Incident location fields and filters rely on free-text entry rather than standardized administrative regions, making filter accuracy dependent on consistent spelling between reporters and searchers.
* **Cloudinary Media Cleanup Constraint (*Orphaned Media*):** Deleting posts or replacing/removing profile photos deletes only the Firestore references, leaving historical assets in Cloudinary because client apps lack server-side Admin API secrets.
* **External Service Dependencies and Quotas:** Authentication and database services depend on Google Firebase, media hosting on Cloudinary (*unsigned upload preset*), and email delivery on EmailJS (which currently requires replacing placeholder service credentials in code), subjecting reliability to each provider's quotas and configuration.
* **Connectivity:** Active internet access is required for real-time report synchronization, chat messaging, and image uploads.
