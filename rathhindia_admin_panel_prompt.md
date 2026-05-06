# RathhIndia Travel Admin Panel — Build Prompt

Build a **fully functional single-page frontend Admin Panel** for the travel website **rathhindia.in** using only HTML, CSS, and vanilla JavaScript (no backend required — use localStorage for data persistence). The design should be **luxury travel editorial** in aesthetic — deep navy/midnight tones, warm gold accents, clean serif headings paired with a refined sans-serif body font (e.g. Playfair Display + DM Sans from Google Fonts). Avoid purple gradients and generic UI kit aesthetics entirely.

---

## 🔐 LOGIN PAGE

- Full-screen login with the **RathhIndia logo/wordmark** and a background travel photo (use an Unsplash travel image URL)
- Two fields: **Admin ID** (6-digit numeric) and **Password**
- A styled "Login" button
- On success, route to Dashboard. On failure, show inline error
- Store a default admin: `{ id: "100001", password: "admin123", name: "Super Admin", addedBy: "system" }`

---

## 🧭 LAYOUT AFTER LOGIN

- **Fixed left sidebar** (dark navy) with the logo at top and navigation items:
  1. Dashboard
  2. Trips
  3. Enquiries
  4. Bookings
  5. Admins *(last)*
- Active state highlighted in gold
- Logged-in Admin ID shown at the bottom of sidebar with a Logout button
- **Main content area** on the right, changes based on selected nav item

---

## 📊 DASHBOARD

Four stat cards in a 2×2 or 4-column row:

- **Total Trips** — count from localStorage
- **Pending Enquiries** — count of enquiries with status `pending`
- **Total Bookings** — count from localStorage
- **Deals Closed** — count of bookings with status `closed`

Each card should have an icon, number, and label. Animate the numbers counting up on load.

---

## ✈️ TRIPS SECTION

### List View
- Page heading "Trips" with a gold **"+ New"** button top-right
- Each trip shown as a card/row with: Thumbnail (small), Trip Title, and action icons (✏️ Edit, 🗑️ Delete)

### "New Trip" Popup (large modal, ~80vw × 90vh, scrollable)

Form fields:

1. **Thumbnail Image** — file upload input (store as base64 in localStorage)
2. **Reference Media** — text input for video/image URL
3. **Trip Title** — text input
4. **Day-wise Itinerary** — dynamic section:
   - Default: 1 day with label "Day 1" and a textarea for description
   - **"+ Add Day"** button appends a new Day block (Day 2, Day 3…)
   - Each day block has a remove (×) button
   - Day descriptions support multiline text
5. **What's Included** — dynamic list:
   - Default: 1 text input row
   - **"+ Add Point"** icon/button adds new rows
   - Each row has a remove (×) button
6. **What's Not Included** — same dynamic structure as above

Footer: **Save Trip** button (gold) + **Cancel** button

### Edit Trip
Opens same popup pre-filled with trip data. Updates in localStorage on save.

### Delete Trip
On clicking 🗑️, show a small confirmation modal asking for **Admin ID + Password**. Only delete if credentials match a stored admin.

---

## 📋 BOOKINGS SECTION

### Create Booking
**"+ New Booking"** button opens a popup form:

1. **Admin** — dropdown listing all Admin IDs from localStorage
2. **Trip/Event** — dropdown listing all Trip titles from localStorage
3. **Customer Details:**
   - Full Name
   - Mobile Number
   - Email ID
   - Age
   - Address (textarea)
4. **Status** — dropdown: `Active` / `Closed`

On save, auto-generate a **Booking ID** in format `RITH-XXXXXX` (random 6 chars).

### List View
Table/card list of all bookings showing Booking ID, Customer Name, Trip, and Status.

### Booking Detail Popup
Click any booking row → opens popup showing all details including the generated Booking ID, formatted neatly.

---

## 📨 ENQUIRIES SECTION

- **No "Add" button** in this section
- Pre-populate with 3–5 dummy enquiries in localStorage on first load
- Each enquiry shows: Name, Email, Mobile, Message snippet, Status badge
- Admin can toggle status between **Pending** (amber badge) and **Done** (green badge) using a button on each row
- Default status: `pending`
- Clicking a row opens a popup with full enquiry details

Each dummy enquiry should have: `name`, `email`, `mobile`, `message`, `status: "pending"`, `date`

---

## 👤 ADMINS SECTION *(last in nav)*

### List View
Table of all admins: Admin ID, Added By, Date Added, Actions (👁️ View, ✏️ Edit)

### "Add Admin" Flow
**"+ Add Admin"** button opens a popup:

1. **New Admin ID** — 6-digit numeric input (validate uniqueness)
2. **Password** — password input
3. **Confirm Password**
4. Submit → triggers a **second verification popup** asking for the **currently logged-in admin's ID and Password** to confirm
5. On verified success: save new admin with `addedBy: <currentAdminId>` and `dateAdded: <today>`

### View Admin Popup
Shows all details including who added them and the date added.

### Edit Admin Popup
Allows changing password only (Admin ID cannot be changed). Requires current admin credentials to confirm the change.

---

## 🎨 DESIGN TOKENS

```
Background:    #0a0f1e   (deep navy)
Surface:       #111827
Card:          #1a2235
Accent/Gold:   #c9a84c
Text Primary:  #f0ece0
Text Muted:    #8a8fa8
Success:       #4ade80
Warning:       #fbbf24
Error:         #f87171
Border:        rgba(201, 168, 76, 0.2)
```

**Fonts:** `Playfair Display` (headings) + `DM Sans` (body) — load from Google Fonts.

- Popups: dark overlay backdrop, smooth **fade + scale-in animation**, gold-bordered header
- Forms: floating label styles or clearly styled labels
- Buttons: subtle hover lift effects

---

## 💾 DATA PERSISTENCE

Use `localStorage` with these keys:

| Key | Description |
|---|---|
| `rathi_admins` | Array of admin objects |
| `rathi_trips` | Array of trip objects |
| `rathi_bookings` | Array of booking objects |
| `rathi_enquiries` | Array of enquiry objects |
| `rathi_session` | Currently logged-in admin ID |

On first load (empty localStorage), seed default data:
- 1 default admin
- 3 sample trips
- 5 sample enquiries
- 2 sample bookings

---

## ✅ FUNCTIONAL REQUIREMENTS

- All CRUD operations must work with localStorage
- No page reloads — everything is SPA-style with JS show/hide
- All popups closable via × button or clicking the backdrop
- Form validation with inline error messages (required fields, format checks)
- Responsive for 1280px+ desktop screens
- Smooth fade transitions between sections

---

## 📦 DELIVERABLE

A single self-contained `index.html` file with all HTML, CSS, and JavaScript inlined. No external dependencies except Google Fonts and optionally a CDN icon library (e.g. Lucide Icons or Phosphor Icons via CDN).
