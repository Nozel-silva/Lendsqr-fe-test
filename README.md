# Lendsqr Admin Console

A frontend engineering assessment project replicating the Lendsqr Admin Console — built with React, TypeScript, and SCSS.

## 🔗 Live Demo

[https://emmanuel-agafie-lendsqr-fe-test.vercel.app](https://emmanuel-agafie-lendsqr-fe-test.vercel.app)

## 📁 Repository

[https://github.com/Nozel-silva/lendsqr-fe-test](https://github.com/Nozel-silva/lendsqr-fe-test)

---

## 📸 Pages

- **Login** — Two-column layout with form validation
- **Dashboard** — Stat cards showing live user metrics
- **Users** — Paginated table of 500 users with filter and actions
- **User Details** — Full user profile with tabbed sections

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| React | UI framework |
| TypeScript | Type safety |
| SCSS Modules | Component-scoped styling |
| React Router DOM | Client-side routing |
| MockAPI.io | Mock REST API |
| Vercel | Deployment |

---

## ✨ Features

- ✅ Login with email and password validation
- ✅ Route protection — redirects to login if not authenticated
- ✅ 500 mock users — 100 from MockAPI.io + 400 programmatically generated
- ✅ Filter users by organization, username, email, phone and status
- ✅ Blacklist and Activate users directly from the table
- ✅ View full user details including personal info, employment, socials and guarantors
- ✅ User data persisted in localStorage for caching
- ✅ Pagination with configurable rows per page
- ✅ Mobile responsive layout
- ✅ Logout functionality

---

## 🚀 Getting Started

### Prerequisites
- Node.js v16 or higher
- npm

### Installation

Clone the repository:
```bash
git clone https://github.com/Nozel-silva/lendsqr-fe-test.git
```

Navigate into the project:
```bash
cd lendsqr-fe-test
```

Install dependencies:
```bash
npm install
```

Start the development server:
```bash
npm start
```

Open your browser and go to:
```
http://localhost:3000
```

---

## 🔐 Login Credentials

Any valid email format and password of at least 6 characters will work.

Example:
```
Email: test@email.com
Password: 123456
```

---

## 📂 Project Structure
```
src/
├── assets/          # Logo and images
├── components/
│   ├── Navbar/      # Top navigation bar
│   └── Sidebar/     # Side navigation menu
├── pages/
│   ├── Login/       # Login page
│   ├── Dashboard/   # Dashboard page
│   ├── Users/       # Users list page
│   └── UserDetails/ # User details page
├── styles/
│   ├── _variables.scss  # Global SCSS variables
│   └── global.scss      # Global styles
├── types/
│   └── index.ts     # TypeScript interfaces
└── utils/
    └── mockData.ts  # Mock user data generator
```

---

## 🌐 Data Approach

The assessment required 500 mock users. MockAPI.io was used as the primary data source but its free plan limits generation to 100 records. To meet the 500 user requirement:

- **100 users** fetched from MockAPI.io via HTTP GET request
- **400 users** programmatically generated using TypeScript in `mockData.ts`
- Both combined into a single array of 500 users at runtime

---

## 👨‍💻 Author

**Emmanuel Agafie**
- GitHub: [@Nozel-silva](https://github.com/Nozel-silva)
- Email: nuelagafie@gmail.com

---

## 📄 License

This project was built as part of the Lendsqr Frontend Engineering Assessment.
```

