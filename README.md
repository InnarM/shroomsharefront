# 🍄 ShroomShare — Frontend (Vue.js)

This repository contains the frontend for **ShroomShare**, a full-stack web application built during the [**Vali IT!**](https://vali-it.ee/) Fullstack Development Program (2025).  
The project was developed collaboratively by a team of three participants during a **three-week sprint** as part of the program’s final assignment.

---

## 🧩 Project Overview

**ShroomShare** is a web application for discovering, sharing, and discussing mushroom-picking locations across Estonia.  
This repository contains the **client-side interface**, which communicates with the [Spring Boot backend](https://github.com/InnarM/shroomshareback) via RESTful APIs.

The application allows users to:
- Register and log in  
- Browse and view mushroom locations on a map  
- View detailed shroom and location info  
- Add comments and mark favorites  
- Upload and view images  

Some “nice-to-have” features are still under development due to the limited timeframe.

---

## 👥 Team Members

- [@InnarM](https://github.com/InnarM)  
- [@kristiinalokko](https://github.com/kristiinalokko)  
- [@mihkelaan](https://github.com/mihkelaan)

---

## ⚙️ Tech Stack

- **Vue.js 3 (Composition API)**  
- **Vite**  
- **JavaScript (ES6)**  
- **HTML5 / CSS3**  
- **Axios** for HTTP requests  
- **Leaflet.js** for interactive maps  

---

## 🖥️ Project Structure

```
src/
├── assets/            # Images, styles, and static data
├── components/        # Reusable UI components
│   ├── map/           # Map views and base layers
│   ├── modal/         # Pop-up modals for actions
│   ├── pagination/    # Pagination components
│   └── rating/        # Star rating components
├── router/            # Vue Router configuration
├── services/          # Axios API service modules
└── views/             # Main application views (Home, Profile, Login, etc.)
```

---

## 🚀 Getting Started

### Clone the repository
```bash
git clone https://github.com/<your-frontend-repo>.git
cd shroomsharefront
```

### Install dependencies
```bash
npm install
```

### Run the app
```bash
npm run dev
```

The app will start on **http://localhost:5173** (or another available port).  
Make sure the backend is running at **http://localhost:8080**.

---

## 🌐 API Integration

The frontend communicates with the backend via RESTful API calls through Axios.  
All service modules are located in the `src/services/` directory, including:

- `LoginService.js`  
- `RegisterService.js`  
- `ShroomService.js`  
- `LocationService.js`  
- `CommentService.js`  
- `FavoriteService.js`

These manage API requests for authentication, CRUD operations, and data fetching.

---

## 🧠 Main Features

- Responsive UI with reusable components  
- RESTful API integration  
- Interactive maps (Leaflet.js)  
- Authentication (login / registration)  
- Comments, favorites, and user profiles  
- Image upload & preview  
- Clean modular structure for scalability  

---

## 💡 About Vali IT!

[**Vali IT!**](https://vali-it.ee/) is an intensive Estonian full-stack development training program focusing on practical, project-based learning.  
Participants learn Java, Spring Boot, databases, and modern frontend development (Vue.js) while collaborating in teams to build real-world applications.

---

## 🏁 Project Status

This repository represents the **MVP version** of ShroomShare.  
Due to the limited three-week timeframe, some optional features and UI enhancements are still in progress.

---

## 📄 License

This project was developed for educational purposes as part of the **Vali IT! Fullstack Developer Program (2025)** and is not intended for commercial use.
