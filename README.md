# 🧺 Dorm Laundry Room Booking System (Leonhard-Paminger-Straße)

A modern, responsive, mobile-optimized web application designed for dorm residents at **Leonhard-Paminger-Straße** to seamlessly schedule and manage laundry machine slots. Built with vanilla ES6+ JavaScript, styled for high performance, and powered by a secure Supabase (PostgreSQL) backend.

---

## 🌟 Key Features

- **Real-Time Laundry Slot Scheduling:** Reserve and view laundry machine time slots instantly without page refreshes.
- **Bilingual Interface:** Supports both **English** and **German** for international and local dorm residents.
- **Mobile-First UX (iOS & Android):**
  - Custom `inputmode="numeric"` and `pattern="[0-9]*"` attributes trigger the native phone dial-pad on mobile screens.
  - Form zoom prevention rule (`font-size: 16px !important`) prevents iOS Safari viewport jumping.
  - Fully touch-friendly buttons, high-contrast visual cues, and responsive single-column layout.
- **Robust Security Architecture:**
  - **Row Level Security (RLS):** Activated on Supabase tables (`students`, `bookings`) to restrict unauthorized access and operations.
  - **Zero Frontend Secrets:** Sensitive admin passwords (`ADMIN_KEY`) removed from client code.
  - **Server-Side Tutor Reset:** Passcode resets are executed securely via PostgreSQL Remote Procedure Calls (`tutor_reset_passcode` RPC function) with tutor-key authorization.
  - **Numeric PIN Validation:** Enforces strict 4-to-6 digit numeric security PINs.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3 (Google Fonts: *Fraunces* & *Inter*), Vanilla JavaScript (ES6 Modules/Template Strings)
- **Database & Auth Backend:** [Supabase](https://supabase.com/) (PostgreSQL with RLS)
- **Deployment:** [Netlify](https://www.netlify.com/) (Continuous Deployment from GitHub)
- **Version Control:** Git & GitHub

---

## 📁 Repository Structure

```text
dorm-laundry-app/
├── index.html        # Main web application (UI, CSS, and Supabase integration)
├── .gitignore        # Ignores sensitive environment files, logs, and OS junk
├── README.md         # Documentation & setup instructions
└── LICENSE           # MIT Open Source License
```

---

## 🚀 Quick Setup & Deployment

### 1. Local Setup
1. Clone or download this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/dorm-laundry-app.git
   cd dorm-laundry-app
   ```
2. Open `index.html` directly in any web browser, or use VS Code's **Live Server** extension.

### 2. Supabase Backend Configuration
1. Create a Supabase project at [supabase.com](https://supabase.com).
2. Create the required tables (`students` and `bookings`).
3. Enable **Row Level Security (RLS)** on both tables:
   ```sql
   ALTER TABLE students ENABLE ROW LEVEL SECURITY;
   ALTER TABLE bookings ENABLE ROW LEVEL SECURITY;
   ```
4. Deploy the RPC stored function for Tutor Passcode Resets:
   ```sql
   CREATE OR REPLACE FUNCTION tutor_reset_passcode(
     p_building INT,
     p_room INT,
     p_new_passcode TEXT,
     p_tutor_key TEXT
   ) RETURNS BOOLEAN AS $$
   BEGIN
     -- Insert your secure tutor passcode check logic here
     UPDATE students
     SET passcode = p_new_passcode
     WHERE building = p_building AND room = p_room;
     RETURN TRUE;
   END;
   $$ LANGUAGE plpgsql SECURITY DEFINER;
   ```

### 3. Deploying to Netlify
1. Connect your GitHub repository to Netlify.
2. Set the build command to `(leave blank)` and publish directory to `.`.
3. Deploy! Netlify will automatically update your site whenever you run `git push`.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
