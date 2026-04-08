<div align="center">
  <h1>🎬 Video Rental Store</h1>
  <p>A full-stack web application designed to manage a video inventory system. Easily track available stock, handle rentals, process returns, and maintain an audit log of all system activity.</p>

  <h3>
    <a href="https://video-rental-store-frontend-1lhdaqekn-aryan75-engs-projects.vercel.app/" target="_blank">Frontend Live Demo (Vercel) 🚀</a>
    <br><br>
    <a href="https://video-rental-store-backend-production.up.railway.app/api/videos" target="_blank">Backend Live API (Railway) 🚂</a>
  </h3>
</div>

---

## 🔗 Live URLs & Environment References

* **Frontend:** `https://video-rental-store-frontend-1lhdaqekn-aryan75-engs-projects.vercel.app/`
* **Backend API Base:** `https://video-rental-store-backend-production.up.railway.app` 

*(Note: When developing or connecting alternative frontends such as React/Vite, set your `.env` target explicitly: `VITE_API_URL=https://video-rental-store-backend-production.up.railway.app`)*

---

## 🛠️ Tech Stack & Architecture

This repository adopts a decoupled architecture with a standalone frontend and a dedicated backend API.

**Frontend (Client)**
* **Tech**: Pure Vanilla HTML5, CSS3, ES6 JavaScript
* **Hosting**: Deployed seamlessly on [Vercel](https://vercel.com/)
* **Logic**: Interacts dynamically with the RESTful API backend using native `Fetch API`

**Backend (Server)**
* **Tech**: Java 11, Spring Boot 2.7.0, Spring Data JPA
* **Hosting**: Deployed and containerized on [Railway](https://railway.app/)
* **Database**: In-memory H2 Database for rapid transactional data storage
* **Build**: Maven

---

## ✨ Features

* **Inventory Management**: Add new movies or completely remove them from the store hierarchy.
* **Rentals & Returns**: Issue rentals to customers marking them as unavailable, and seamlessly toggle them back to available when returned.
* **Dynamic Status Flags**: Visual indicators reflecting whether a video is `Available` or `Rented Out`.
* **Activity Audit Logging**: A fully automated chronological activity log that permanently records all interactions globally across the application.

---

## 🚀 Local Development Setup

If you wish to run the app on your local machine, follow these instructions:

### 1. Start the Spring Boot Backend
1. Ensure you have **Java 11+** and **Maven** installed.
2. Navigate into the backend directory:
   ```bash
   cd backend
   ```
3. Run the Spring Boot wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```
4. The server will boot up and expose APIs on `http://localhost:8080`.

### 2. Start the Frontend
1. The frontend strictly requires no build step! Navigate to the frontend UI package:
   ```bash
   cd frontend
   ```
2. You can serve the static files using Python, Node, or simply use an IDE plugin like **Live Server** (VS Code) to run `index.html`.
3. By default, the app is pre-configured to automatically switch to `localhost` when run locally. It will auto-detect your local environment and route API fetches seamlessly against the running Spring Boot instance.

---

## 🌐 Endpoints Structure

The Java backend gracefully exposes cross-origin secure APIs:
* `GET /api/videos` - Retrieve full video payload and status.
* `POST /api/videos/add` - Append a video to DB.
* `POST /api/videos/remove` - Delete video entirely.
* `POST /api/videos/rent` - Mark video status as rented.
* `POST /api/videos/return` - Revert video status to available.
* `GET /api/audits` - Fetch full activity system log.

---

> Built with ❤️ by Aryan.
