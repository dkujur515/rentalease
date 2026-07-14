# 💻 RentEase Frontend

This is the React 19 / Vite / Tailwind CSS frontend application for RentEase.

## 🚀 Setup & Execution Guide (macOS)

### Option A: Using the Local Portable Node.js (Zero Setup)

If you don't have Node.js installed globally on your Mac, use the pre-downloaded portable Node.js binaries from the `.node` folder at the project root:

1. **Navigate to the frontend folder**:
   ```bash
   cd frontend
   ```
2. **Load the local Node path and install dependencies**:
   ```bash
   export PATH="/Users/deepomankujur/Desktop/RentEase-main 2/.node/bin:$PATH"
   npm install
   ```
3. **Start the Vite development server**:
   ```bash
   npm run dev
   ```
   *The application will boot on `http://localhost:5173`.*

---

### Option B: Using Global Node.js

If you have Node.js installed globally:

1. **Navigate to the frontend folder**:
   ```bash
   cd frontend
   ```
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Start the development server**:
   ```bash
   npm run dev
   ```
   *The application will boot on `http://localhost:5173`.*

## 🔌 API Endpoint Configuration
The frontend is configured to connect to the backend API at `http://localhost:5001/api` (updated from port 5000 to avoid conflicts with macOS Control Center/AirPlay Receiver).
