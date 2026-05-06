# 📚 Smart Library — Management System

![Smart Library](https://img.shields.io/badge/Smart%20Library-Management%20System-5b21b6?style=for-the-badge&logo=bookstack&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Connected-orange?style=for-the-badge&logo=firebase&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-success?style=for-the-badge&logo=github&logoColor=white)

> A fully responsive, cloud-connected Library Management System built with HTML, CSS, JavaScript and Firebase.

🌐 **Live Site:** [vinayyeranedi-beep.github.io/libranet](https://vinayyeranedi-beep.github.io/libranet)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **Login System** | Admin / Librarian / Staff roles |
| 📚 **Books** | Add, edit, delete, search, filter by genre |
| 👥 **Members** | Manage members with auto IDs (SML0001...) |
| 📤 **Issue Books** | Issue books with due dates |
| 📥 **Returns** | Process returns with auto fine calculation |
| ⚠️ **Overdue Detection** | Auto detects overdue books and calculates fine |
| 📊 **Dashboard** | Live statistics — books, members, issues, fines |
| 📱 **Responsive** | Works on phones, tablets and laptops |
| ☁️ **Firebase Cloud** | Real-time sync across all devices |
| 🎨 **Royal Purple Theme** | Beautiful modern UI design |

---

## 🚀 Setup & Deploy

### Step 1 — Create Firebase Project
1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add project** → name: `libranet` → Create
3. Enable **Firestore Database** → Start in test mode
4. Enable **Authentication → Email/Password**

### Step 2 — Get Firebase Config
1. Click ⚙️ gear → **Project Settings** → **Your Apps** → `</>` Web
2. Register app → copy `firebaseConfig`

### Step 3 — Add Config to index.html
Open `index.html` → find this section → replace with your values:

```js
const FIREBASE_CONFIG = {
  apiKey:            "YOUR_API_KEY",
  authDomain:        "YOUR_PROJECT_ID.firebaseapp.com",
  projectId:         "YOUR_PROJECT_ID",
  storageBucket:     "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId:             "YOUR_APP_ID"
};
```

### Step 4 — Set Firestore Security Rules
Firebase Console → Firestore → Rules → paste:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```
Click **Publish**

### Step 5 — Upload to GitHub
1. Go to your GitHub repo
2. Upload `index.html` and `README.md`
3. Go to **Settings → Pages → Branch: main → Save**
4. Site live in 2 minutes ✅

### Step 6 — Create First Admin Account
1. Open your live site
2. Click **Register Staff**
3. Fill name, email, password
4. Role → **Admin**
5. Secret Key → `SmartLib2024!`
6. Sign In ✅

---

## 🔐 Roles & Access

| Role | Dashboard | Books | Members | Issues | Returns | Users Tab |
|---|---|---|---|---|---|---|
| **Admin** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Librarian** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Staff** | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |

---

## ⚙️ Settings You Can Change

Open `index.html` → find these lines:

```js
var ADMIN_SECRET = "SmartLib2024!";  // Secret key for staff registration
var DEFAULT_FINE = 5;                 // Rs. per overdue day
var DEFAULT_DAYS = 14;                // Loan period in days
```

---

## 📁 Files

| File | Purpose |
|---|---|
| `index.html` | Complete application — single file |
| `README.md` | This documentation |

> ✅ Logo is embedded inside index.html — no extra files needed!

---

## 🛠️ Built With

- **HTML5 + CSS3 + JavaScript**
- **Firebase Auth** — Login system
- **Firebase Firestore** — Cloud database
- **Google Fonts** — Playfair Display + DM Sans
- **GitHub Pages** — Free hosting

---

<div align="center">
  Made with ❤️ | Smart Library Management System
</div>
