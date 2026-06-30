# NiralFarm 🐄 — Smart Cattle & Dairy Management Platform

An IoT-powered smart cattle management and SaaS platform designed for rural dairy farmers. It tracks cattle health, milk production, IoT collar data, and finances in one place, with built-in multi-lingual translations (English, Hindi, Marathi) and AI-powered health advisory.

---

## 🏗️ Project Structure

This workspace is organized as a monorepo consisting of three primary components:

```
niral/
├── livestock-ui/      # Lightweight, standalone IoT & Live dashboard (HTML/CSS/JS)
├── niral-backend/     # Node.js + Express + MongoDB REST API server
└── niral-saas/        # Vite + React 19 + Tailwind CSS + Dexie (IndexedDB) SaaS Portal
```

---

## 🚀 Component Breakdown & Features

### 1. 🌾 Livestock Dashboard (`livestock-ui`)
A lightweight, high-performance static frontend designed to run efficiently on low-resource devices.
* **IoT Smart Collar Integration**: Live tracking of collar signal, location mapping, body temperature, and pulse rate.
* **Herd Management**: Visual registration of cattle, health statuses, and breeding records.
* **Milk Production logs**: Interactive tracking and logs of daily yields.
* **AI-powered Health Advisory**: Interactive advice for common cattle illnesses.
* **Local Language Support**: Multi-lingual interface supporting English, Hindi, and Marathi.

### 2. 🔌 Backend API Server (`niral-backend`)
A secure RESTful API service built to handle authentication, data persistence, and cattle records.
* **Framework**: Node.js + Express.
* **Database**: MongoDB (Mongoose ODM).
* **Security & Rate Limiting**: Out-of-the-box security policies using `helmet`, `cors`, and API rate limiting using `express-rate-limit`.
* **Authentication**: JWT-based secure login.
* **Seeding Script**: Pre-configured mock data generation script (`seed.js`) to get up and running quickly.

### 3. 💼 SaaS Portal (`niral-saas`)
A premium, responsive React-based admin/SaaS console for advanced analytics and herd scaling.
* **Modern Stack**: React 19, Vite, Tailwind CSS.
* **Offline First**: Offline database powered by IndexedDB via **Dexie.js**.
* **Search Engine**: Lightning-fast search queries using **Fuse.js**.
* **Global Translations**: Managed translations using `i18next` and automatic browser language detection.
* **Responsive Layouts**: Fully customized charts and UI panels built with modern styling guidelines.

---

## 🛠️ Installation & Setup

### Prerequisites
Make sure you have the following installed on your system:
* **Node.js** (v18.x or higher recommended)
* **MongoDB** (running locally or a remote MongoDB Atlas cluster)
* **Git**

---

### Setup Instructions

#### Step 1: Run the Backend (`niral-backend`)
1. Navigate into the backend directory:
   ```bash
   cd niral-backend
   ```
2. Install the dependencies:
   ```bash
   npm install
   ```
3. Configure the environment variables. A template `.env` is already configured:
   ```ini
   PORT=4000
   MONGO_URI=mongodb://127.0.0.1:27017/niralfarm
   JWT_SECRET=your_jwt_secret_here
   JWT_EXPIRES_IN=7d
   IOT_POLL_INTERVAL_MS=30000
   NODE_ENV=development
   FRONTEND_URL=http://localhost:5173
   ```
4. Seed the database with mock cattle and IoT telemetry records:
   ```bash
   npm run seed
   ```
5. Start the development server:
   ```bash
   npm run dev
   ```
   *The server will start on `http://localhost:4000`.*

---

#### Step 2: Run the SaaS Frontend (`niral-saas`)
1. Navigate to the SaaS directory:
   ```bash
   cd ../niral-saas
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   *The client will start on `http://localhost:5173`.*

---

#### Step 3: Run the Static Dashboard UI (`livestock-ui`)
No installation is required. You can:
* Open `livestock-ui/index.html` directly in your browser.
* Or serve the directory using any static file server (e.g., Live Server extension in VS Code).

---

## 🗃️ Tech Stack Summary

* **Frontend Framework**: React 19, HTML5, CSS3, ES6+ JavaScript
* **Styling**: Tailwind CSS, Vanilla CSS
* **State & DB Client**: Dexie.js (IndexedDB wrapper)
* **Search**: Fuse.js
* **Internationalization**: i18next & react-i18next
* **Icons**: lucide-react
* **Backend Framework**: Express.js
* **Database**: MongoDB (Mongoose)
* **Utility Libraries**: Axios, Morgan, Bcryptjs, Jsonwebtoken
