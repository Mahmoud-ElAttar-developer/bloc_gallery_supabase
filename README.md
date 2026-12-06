# 🖼️ BLoC Gallery Supabase - Cloud Photo Gallery App

**BLoC Gallery Supabase** is a modern cloud-backed photo gallery mobile application built with **Flutter**. It combines **BLoC** for predictable state management, **Flutter Hooks** for clean widget lifecycle handling, and **Supabase** for seamless cloud image storage and retrieval.

---

## ✨ Key Features

- **☁️ Cloud Image Storage & Sync:** Upload, fetch, and manage user photos securely in the cloud using **Supabase Storage** (`supabase_flutter`).
- **📸 Seamless Media Selection:** Pick images directly from the device gallery or camera via `image_picker`.
- **🔑 Collision-Free File Naming:** Generates unique identifiers for uploaded media assets using `uuid`.
- **⚡ Event-Driven Architecture (BLoC):** Clean separation between UI and business logic using `flutter_bloc` and `bloc`.
- **🪝 Clean UI Lifecycle with Hooks:** Reduces boilerplate code and manages widget states efficiently with `flutter_hooks`.

---

## 🛠️ Tech Stack & Packages

- **Framework:** Flutter & Dart
- **Backend & Cloud Storage:** `supabase_flutter`
- **State Management & Hooks:** `flutter_bloc`, `bloc`, `flutter_hooks`
- **Media & Utilities:** `image_picker`, `uuid`

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Install dependencies:**
   ```bash
   flutter pub get
   ```
3. **Configure Supabase:**
   Add your Supabase Project URL and Anon Key in your configuration file.
4. **Run the app:**
   ```bash
   flutter run
   ```
