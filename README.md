# 🌟 Bonus

**Bonus** is a cross-platform mobile application built with **Flutter**, **Riverpod**, and **Firebase** designed to help parents and teachers track, motivate, and reward children's daily behavior through a simple, engaging virtual economy.

---

## ✨ Key Features

* **🎯 Point-to-Card Virtual Economy:** Children earn or lose points (`+/-`) for daily tasks, habits, and behavior. Every **100 points** automatically converts into **1 Card**.
* **🎁 Custom Rewards Store:** Parents and teachers can create customized, real-world rewards (e.g., *"30 mins extra screen time"*, *"Trip to the zoo"*) priced in Cards. Children can browse the store and redeem their Cards once they reach their goals.
* **🔑 Multi-Caregiver Sync:** Parents, guardians, and teachers can seamlessly link to the same child's profile across devices using a unique **Sync Key** (e.g., `A8F-92K`).
* **📋 Role-Based Activity Log:** Full transparency and accountability with a real-time history log tracking exactly which caregiver added or deducted points, for what reason, and when.

---

## 🛠️ Tech Stack

* **Framework:** [Flutter](https://flutter.dev/) (Dart)
* **State Management:** [Riverpod](https://riverpod.dev/)
* **Backend & Database:** [Firebase](https://firebase.google.com/) (Cloud Firestore, Firebase Authentication)

---

## 🚀 Getting Started

### Prerequisites

* [Flutter SDK](https://docs.flutter.dev/get-started/install) (3.x or higher recommended)
* [Dart SDK](https://dart.dev/get-dart)
* A configured [Firebase Project](https://console.firebase.google.com/)
* [FlutterFire CLI](https://firebase.flutter.dev/docs/cli/) (for Firebase setup)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Amr-Alaa-ElDin/bonus.git
   cd bonus
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase:**
   * Create a new project in the Firebase Console.
   * Enable **Authentication** and **Cloud Firestore**.
   * Run the FlutterFire CLI to link your Firebase project and generate `firebase_options.dart`:
     ```bash
     flutterfire configure
     ```

4. **Run the app:**
   ```bash
   flutter run
   ```

---


## 🗺️ Roadmap

- [x] Core Point-to-Card conversion engine
- [x] Multi-caregiver profile linking via Sync Key
- [x] Custom Rewards Store & redemption flow
- [x] Role-based activity logs

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
