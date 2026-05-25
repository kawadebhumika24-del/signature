# Smart School LC & Bonafide Generator
A premium, highly secure **School Document Management System** built with **Electron.js, React.js, Tailwind CSS, Node.js (Express), and Supabase**.

---

## 🏛️ Project Directory Structure
The repository is modularly organized as follows:
```text
├── database/
│   └── schema.sql                 # Complete PostgreSQL schema (RLS Policies & triggers)
├── backend/
│   ├── utils/
│   │   └── encryption.js          # AES-256 Aadhaar data encryption utility
│   ├── .env.example               # Backend environment keys template
│   ├── server.js                  # Node/Express API (Excel parsing, DB backups, promotion engine)
│   └── package.json               # Backend dependencies definitions
├── frontend/
│   ├── electron/
│   │   └── main.js                # Electron application frame loader
│   ├── src/
│   │   ├── components/            # UI components (Form, Search, Timeline, Confirm modals)
│   │   ├── context/               # Global Authentication context (Session listeners)
│   │   ├── utils/
│   │   │   ├── api.js             # Secure Axios client (Dynamic Bearer token headers)
│   │   │   ├── pdfGenerator.js    # A4/A5 Certificate builder using jsPDF
│   │   │   └── supabaseClient.js  # Supabase client instantiation
│   │   ├── App.jsx                # Main workspace routing container
│   │   ├── index.css              # Corporate stylesheets (custom glassmorphism & shimmers)
│   │   └── main.jsx               # React virtual DOM entry point
│   ├── tailwind.config.js         # Styled branding themes
│   ├── vite.config.js             # Vite configuration pipelines
│   └── package.json               # Frontend & Electron compilation scripts
├── certificates/                  # Local PDF caching storage directory (Automated)
├── uploads/                       # Temporary excel import repository (Automated)
├── ex_students/                   # Graduation cohort JSON backup folder (Automated)
└── logs/                          # Local security auditing registry (Automated)
```

---

## ⚡ Key Features

1. **Enterprise Authentication System**: Supabase auth integrations backing distinct **Admin** and **Staff** capabilities.
2. **Double Redundancy Security Logs**: Custom timeline triggers mapping all user events directly to Supabase and logging them locally in `/logs/activity.log`.
3. **GDPR/Aadhaar Protections**: Sensitive numbers undergo immediate **AES-256-CBC encryption** on Express endpoints. Staff views are masked (`XXXX-XXXX-1234`), while Admins can decrypt them for verification.
4. **High Fidelity Certificate Builder**: Implements custom double-lined margins, stamps, and layout alignments compiling school registers to downloadable PDFs.
5. **Annual Promotion Restructurer**: Automated promotion sequences mapping classes up by one standard, archiving graduates to historical JSON directories and tables.
6. **Robust Excel Integrations**: Batch-upload active classes via spreadsheets, and export full reports in a custom grid stylesheet.
7. **One-Click Backup & Recovery**: Instantly download whole system backup packages as unified JSON profiles, or parse backups to restore the entire database.

---

## 🛠️ Step-by-Step Installation & Setup

### Part 1: Supabase Database Configurations

1. **Create Database Tables**:
   - Go to your **Supabase Workspace &rarr; SQL Editor**.
   - Copy the contents from `database/schema.sql` and run the script. This creates all tables (`users`, `students`, `ex_students`, `generated_documents`, `activity_logs`), configures Row-Level Security (RLS) policies, and creates the automatic profile sync trigger on new auth users.

2. **Configure Storage Buckets**:
   - Navigate to **Storage** inside your Supabase dashboard.
   - Create two separate **Public Buckets**:
     - `student-photos` (Used for uploading student photos)
     - `certificates` (Used for archiving generated certificates)
   - Add access policies allowing **Authenticated Users** to read, upload, and update files in these buckets.

---

### Part 2: Backend REST Server Configuration

1. Navigate to the `backend/` directory:
   ```bash
   cd backend
   ```
2. Install Node.js dependencies:
   ```bash
   npm install
   ```
3. Copy the environment template:
   ```bash
   cp .env.example .env
   ```
4. Configure your `.env` keys:
   - **`PORT`**: Default `5000`.
   - **`SUPABASE_URL`** & **`SUPABASE_ANON_KEY`**: Obtain from your Supabase *Project Settings &rarr; API*.
   - **`AADHAAR_ENCRYPTION_KEY`**: Provide a random 32-byte hexadecimal key (64 characters) to secure AES-256 encryptions.
     - *Generator command:* `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`

5. Run the development API server:
   ```bash
   npm run dev
   ```

---

### Part 3: Frontend & Electron Client Configuration

1. Navigate to the `frontend/` directory:
   ```bash
   cd ../frontend
   ```
2. Install Node.js dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` configuration file in `frontend/`:
   ```env
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
   VITE_BACKEND_URL=http://localhost:5000/api
   ```
4. Run the Electron client in hot-reloaded development mode:
   ```bash
   npm run electron:dev
   ```

---

## 📦 Compiling Windows Desktop App (`.exe`)

To compile the React files and pack the entire project into a clean, single-click Windows `.exe` installer:

1. Inside the `frontend/` directory, compile static files and run Electron Builder:
   ```bash
   npm run dist
   ```
2. Once complete, find the compiled installers in the output directory:
   - **`frontend/dist-electron/Smart School LC & Bonafide Generator Setup 1.0.0.exe`**

---

## 🔒 Security Guidelines
* **Aadhaar Privacy**: Aadhaar numbers are never sent over the network in plain text. Encryption happens prior to SQL insertion.
* **Role Check Controls**: Admin views (Promotion panels, DB restoration, Settings audits) are locked behind role checks on the React frontend AND validated inside token authentication middlewares on the Express backend!
