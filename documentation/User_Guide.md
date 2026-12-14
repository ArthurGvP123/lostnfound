# User Guide for Lost n Found

This guide follows the **Diátaxis** framework (*Tutorials, How-To Guides, Reference, Explanation*) to help **Lost Reporters** and **Found Reporters** use the **Lost n Found** platform effectively.

## 1. Tutorials: Getting Started from Scratch

### A. Registration, Sign-In, and Browsing the Catalog
1. Open Lost n Found at `https://lostnfound-6983c.web.app`. Unauthenticated visitors are redirected automatically to `/login`.
2. Click **Daftar disini** to open `/register` and fill in your full name, WhatsApp number, email, and password (minimum 6 characters), or click **Google** on `/login` for one-click sign-in.
3. On the **Home** page (`/`), switch between **Barang Hilang** and **Ditemukan** tabs to browse active reports in real time. Each card displays a **HILANG** or **DITEMUKAN** badge and an **Ada Imbalan** tag when a reward is offered.
4. Use the title search box or click **Filter** to narrow results by category, location, and incident date. Click **Reset** inside the filter panel (or **Hapus semua filter** in the empty state) to restore all active listings.
5. When a card has multiple photos, hover over the image area and click the `‹` or `›` arrows to browse photos and check the counter (such as `1/3`) directly on the card before opening the detail modal.

### B. Publishing Your First Report (Lost or Found)
1. Click the floating `+` button at the bottom-right of Home (or **Buat Baru** inside `/manage-posts`) to open `/add-post`.
2. Toggle the report mode at the top between **Barang Hilang** and **Barang Ditemukan**.
3. Click the upload area to select between 1 and 5 photos of the item. Once at least one photo is chosen, click **+ Tambah Foto Lain** to add more (up to 5 total), or click `✕` on any thumbnail to remove it.
4. Fill in item name, category, incident date, location, and detailed description. When **Barang Hilang** is selected, check **Tawarkan Imbalan?** if you wish to offer a reward.
5. Click **Terbitkan Info Kehilangan** (or **Terbitkan Info Penemuan**). Once the confirmation toast appears, the app returns to the previous page. To cancel before submitting, click the floating left-arrow button (**Kembali**) at the bottom-right corner.

## 2. How-To Guides

### How to Contact a Reporter, Open Messages, and Send Proof Photos
1. **Start a chat from the catalog:** On **Home** (`/`), click a matching item card to open its detail modal showing full photos, **Tersedia Imbalan** (if offered), and reporter info, then click **Hubungi**. (If you click this on your own post, an alert explains that you cannot message yourself.)
2. **Open your inbox anytime:** Beyond item cards, you can open **Pesan** (`/chat`) anytime via the **chat bubble icon** in the top-right navigation bar or **Chat** inside the profile dropdown.
3. **Track unread messages:** The chat icon in the navigation bar shows a red numeric badge (`9+` when over 9), and `/chat` highlights unread conversations with a pink background and unread count. Clicking a conversation clears its unread indicator immediately.
4. **Send text and proof photos:** Type your message and press send, or click the image icon beside the input field to attach proof-of-ownership or item condition photos. While uploading, the input field disables temporarily with **Mengupload gambar...**.
5. **View full-screen photos & mobile navigation:** Click any photo inside a message bubble to view it full-screen, then click the image or dark backdrop to close. On mobile screens, tap the `←` arrow in the chat header to return to the conversation list.

### How to Manage, Delete, or Mark Posts as Resolved
1. Open the profile dropdown in the top-right navigation bar and choose **Kelola Post** (`/manage-posts`).
2. Switch across **Barang Hilang**, **Ditemukan**, and **Selesai** tabs to track your listings, or click the refresh icon to reload manually.
3. **Delete a post:** Click **Hapus** on a row and confirm with **Ya, Hapus**.
4. **Mark an item returned:** Click **Selesai** on an active post, then select who recovered the item (**Pengguna Lost N Found** or **Pihak Luar / Ditemukan Sendiri**).
5. The post moves to the **Selesai** tab and disappears from the public Home feed. A thank-you donation modal then displays copyable BCA and ShopeePay numbers with a 5-second countdown close button.

### How to Edit Your Profile and Crop Your Avatar (1:1)
1. Open the profile menu in the navigation bar and select **Profil Saya** (`/profile`).
2. **Edit text details:** Click **Edit Profil**, update your full name or WhatsApp number, and click **Simpan Perubahan** (or click **Batal** to discard unsaved edits). Email is read-only.
3. **Upload or replace avatar:** Click the pencil button on your avatar (if a custom photo is already set, choose **Ganti Foto**), pick an image file, adjust pan and zoom in the 1:1 crop modal, and click **Simpan Foto**.
4. **Remove avatar:** Click the pencil button on a custom avatar, select **Hapus**, and confirm to revert to the default avatar.

### How to Navigate Quickly and Sign Out
1. Click the **LOSTNFOUND** brand logo in the top-left navigation bar anytime to return to **Home** (`/`).
2. To sign out, click your profile avatar in the top-right navigation bar, select **Keluar**, and confirm by clicking **Ya, Keluar**.

## 3. Reference

### Item Categories
* `Elektronik`
* `Dokumen`
* `Hewan Peliharaan`
* `Kunci`
* `Aksesoris`
* `Tas/Dompet`
* `Kendaraan`
* `Lainnya`

### Report Statuses
| Status | Description | Visible on Home (`/`) | Tab in Manage Posts (`/manage-posts`) |
| :--- | :--- | :--- | :--- |
| `open` | Active report awaiting owner or finder match | Yes | `Barang Hilang` or `Ditemukan` |
| `resolved` | Closed case (stores `foundBy`: `internal` or `external`) | No | `Selesai` |

### Application Navigation Map
* **Login (`/login`) & Register (`/register`):** Email/Password and Google authentication.
* **Home (`/`):** Real-time catalog of `open` lost and found reports with title search, category/location/date filters, and quick return via the **LOSTNFOUND** Navbar logo.
* **Add Post (`/add-post`):** Form to submit lost or found reports with up to 5 photos, optional reward flag, and a floating back button.
* **Manage Posts (`/manage-posts`):** Personal dashboard to review, manually refresh, delete, or resolve active posts.
* **Chat (`/chat`):** Real-time two-way P2P messaging (accessible via item modals, the Navbar chat icon, or the **Chat** dropdown link) with photo attachments and unread counters.
* **Profile (`/profile`):** Self-service name/WhatsApp editing and 1:1 profile photo cropping.

## 4. Explanation

### Why Do All Pages Require Sign-In First?
Lost n Found wraps all main routes (`/`, `/add-post`, `/manage-posts`, `/chat`, and `/profile`) in `PrivateRoute` so every reporter and searcher is identified by a Firebase Authentication account. This allows users to initiate private P2P conversations immediately without exposing personal WhatsApp numbers on public listings.

### How Do Ownership Verification and Rewards Work?
The catalog connects owners and finders, while **Chat** supports sharing proof photos privately so both parties can verify unique item details. The **Ada Imbalan** badge highlights voluntary rewards on lost reports; physical handover and reward settlement are arranged directly between users outside the application.

### What If a Published Post Contains a Mistake?
In version 1.0, published reports cannot be edited in place so original report details remain consistent. If you need to fix a mistake in text or photos, delete the entry from **Kelola Post** (`/manage-posts`) and submit a fresh listing via **Buat Baru**.
