<h1 align="center">🎬 BlockBuster - Full-Stack DVD Store</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java_11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 11" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
</p>

<p align="center">
  <strong>BlockBuster</strong> is a complete e-commerce ecosystem for purchasing DVDs. It features a native Android mobile app for customers and a custom web-based Admin Panel for store management, both powered by a unified Firebase backend.
</p>

---

## 📖 Overview

This project consists of two integrated parts:
1. **Android Mobile App:** A Java-based shopping application where users can browse movies, manage a cart, place orders via PayHere, and manage their profiles.
2. **Admin Web Panel:** A vanilla HTML/JS dashboard built for store administrators to manage inventory, users, movies, and view sales analytics.

Both applications share a common Firebase backend, utilizing Cloud Firestore for data management and Firebase Storage for media hosting. **Firebase Authentication** is used for customer authentication in the Android application, while the **Admin Panel currently uses a separate custom Firestore-based authentication mechanism**.

## ✨ Key Features

### 📱 Customer Android App
- **Authentication & Profiles:** Email/password login via Firebase Auth, profile updates, and image uploads via Firebase Storage.
- **Dynamic Catalog:** Browse movies by genre, view top-selling DVDs, new arrivals, and discover recommendations (sorted locally based on stored IMDb/Rotten Tomatoes ratings).
- **Shopping Cart & Checkout:** Firestore-backed cart, shipping/billing address capture, and checkout integration with the PayHere Sandbox SDK for payment testing.
- **Stock Management:** Firestore transactions ensure atomic stock updates during the checkout process, helping maintain inventory consistency (Note: This guarantees database consistency, but does not independently verify that the payment was actually received).
- **Extras:** Dark/Light theme toggle, Lottie splash screen, Google Maps store locator, and YouTube trailer intents.

### 💻 Admin Web Panel
- **Analytics Dashboard:** Tracking of total users, daily revenue, DVD sales, and recent activities (calculated locally from Firestore order and user records on page load).
- **Inventory Management:** Full CRUD operations for DVDs, including stock, price, and status toggles.
- **Catalog Management:** Manage movies, actors, directors, genres, and upload associated media.
- **User Management:** View, edit, print, and delete user accounts.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Mobile App** | Java 11, Android SDK 36, XML Layouts, ViewBinding, Glide, Lottie, PayHere SDK, YouTube Intents |
| **Admin Panel** | HTML5, CSS3, Vanilla JS, Bootstrap, jQuery, Firebase SDK v10 |
| **Mobile Auth** | Firebase Authentication |
| **Admin Auth** | Custom Firestore-based authentication |
| **Backend & DB** | Firebase (Cloud Firestore, Storage) |
| **Integrations** | Google Maps API, PayHere Payment Gateway |

## 📸 System Showcase

### 📱 Android App
| Home Screen | Movie Details | Shopping Cart | Checkout |
| :---: | :---: | :---: | :---: |
| <img src="assets/home-screen-part1.png" alt="Home"> | <img src="assets/movie-details-screen-part1.png" alt="Details"> | <img src="assets/cart-screen.png" alt="Cart"> | <img src="assets/checkout-screen.png" alt="Checkout"> |

### 💻 Admin Panel
| Dashboard Analytics | DVD Inventory | User Management | Movie Management |
| :---: | :---: | :---: | :---: |
| <img src="assets/admin-dashboard-page.png" alt="Admin Dashboard"> | <img src="assets/admin-dvd-inventory-table-page.png" alt="Inventory"> | <img src="assets/admin-users-page.png" alt="Users"> | <img src="assets/admin-movie-list-page.png" alt="Movies"> |

## 🗄️ Database & Data Models

The ecosystem utilizes **Cloud Firestore** as the primary NoSQL database, with data synchronized between the Android app and Admin panel.

| Collection | Purpose |
| :--- | :--- |
| `users` | Customer profiles and account information |
| `users/{userId}/cart` | Customer shopping cart items |
| `movies` | Movie information, descriptions, genres, and cast references |
| `dvds` | Physical DVD inventory, pricing, and stock (One movie can have multiple DVD editions/stock records) |
| `orders` | Customer orders, addresses, and transaction details |
| `actors` / `directors` / `genres` | Reference data for catalog management |
| `mpaa_ratings` / `plot_keywords` / `status` | Additional reference data used by the Android app |
| `admin` | Administrative account data (custom auth) |

*(Note: The application does not include a pre-populated database seed file. When setting up a fresh Firebase project, you will need to manually create initial records for `movies`, `dvds`, `actors`, `directors`, and `genres` using the Admin Panel interface).*

## 🏗️ Architecture

BlockBuster follows a **Firebase-based serverless architecture** using Firebase Backend-as-a-Service (BaaS). Both client applications interact directly with shared Firebase services rather than relying on a custom application server.

1. **Android Client:** A native Java application using Activities, Fragments, and ViewBinding to provide customer-facing shopping functionality.
2. **Admin Web Client:** A multi-page application built with HTML, CSS, JavaScript, and Firebase Web SDK modules for administrative operations.
3. **Firebase Backend:** Cloud Firestore provides centralized data storage and synchronization, Firebase Storage manages uploaded media, and Firebase Authentication handles supported authentication workflows.
4. **Transaction Processing:** Firestore transactions maintain atomicity for database operations such as inventory stock updates during checkout.

Both clients operate on the same underlying data, allowing administrative inventory changes and customer-facing catalog information to remain synchronized.

---

## ⚙️ Setup & Installation

To run this project locally, you will need to set up your own Firebase project and configure the API keys.

### Prerequisites
- **JDK 11** (Required for Android Gradle build).
- Android Studio (for the mobile app).
- A web browser and code editor (for the Admin Panel).
- A Firebase account (free tier is sufficient).
- A PayHere Sandbox Merchant Account.
- A Google Maps API Key.

### 1. Firebase Project Setup
1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Enable **Authentication** (Email/Password).
3. Create a **Cloud Firestore** database (start in Test Mode for local development). 
   > ⚠️ **Warning:** Test Mode is intended only for initial development. Configure appropriate Firestore Security Rules before using the application with real data.
4. Enable **Firebase Storage**.
5. Register an **Android App** in Firebase settings to get the `google-services.json` file.
6. Register a **Web App** in Firebase settings to get the `firebaseConfig` object.

### 2. Android App Setup
1. Open the `BlockBuster/` folder in Android Studio.
2. Place your `google-services.json` file into the `app/` directory.
3. Open `AndroidManifest.xml` and add your Google Maps API Key.
4. Configure your PayHere Sandbox Merchant ID and credentials using the project's payment configuration. *(Note: The repository uses a placeholder string `"YOUR_PAYHERE_MERCHANT_SECRET"`. Never commit actual merchant secrets to the repository).*
5. Build and run the app on an emulator or physical device.

### 3. Admin Panel Setup
1. Open the `BlockBusterAdmin/` folder in your code editor.
2. Open `firebaseConfig.js` and paste your Firebase Web App configuration object.
3. Serve the folder using a local web server (e.g., Live Server in VS Code, or Python's `http.server`).
4. Open the local URL in your browser. *(Note: You will need to manually create an admin document in the Firestore `admin` collection to log in).*

### 4. Firestore Indexes
If you have defined composite indexes in the repository, deploy them using the Firebase CLI (`firebase deploy --only firestore:indexes`). If not, some queries (like sorting by ratings) may require composite indexes; if prompted in the browser console, click the link in the error message to auto-generate the required indexes in the Firebase Console.

---

## 🚀 Future Enhancements & Known Issues

> ⚠️ **Security Warning:** This project is an educational build and is **not production-ready**. It contains known security limitations that must be addressed before deploying to a live environment.

*(Note: These are identified improvements to transition the project to an enterprise standard).*
- [ ] **Security:** Move PayHere merchant secrets to a secure backend server (currently uses a placeholder embedded in the client).
- [ ] **Security:** Implement server-side PayHere payment verification before confirming orders and updating inventory (currently relies on client-side success signals).
- [ ] **Security:** Migrate Admin Panel authentication from custom Firestore checks to Firebase Auth with custom claims. (Currently performs a direct Firestore query for username/password, with no hashing visible).
- [ ] **Security:** Implement strict Firestore Security Rules to prevent unauthorized writes to orders and user data.
- [ ] **Architecture:** Introduce Cloud Functions or a secure backend service for privileged administrative and payment operations.
- [ ] **Features:** Complete the placeholder Wishlist and Messaging fragments in the Android app.
- [ ] **Architecture:** Migrate the Android app to MVVM using Jetpack ViewModels.
- [ ] **UX:** Add live `onSnapshot` listeners to the Admin dashboard for true real-time analytics.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)