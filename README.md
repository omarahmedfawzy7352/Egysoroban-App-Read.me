<div align="center">

# 🧮 Egysoroban App

### A commercial cross-platform mobile app for competitive mental math training, built for Egy Soroban Academy.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

![Status](https://img.shields.io/badge/status-live_in_production-34d399?style=flat-square)
![Platform](https://img.shields.io/badge/platform-iOS_%7C_Android-0d7680?style=flat-square)
![Source](https://img.shields.io/badge/source_code-private-990f3d?style=flat-square)

</div>

> 🔒 **This is a showcase repository.** The full source code is kept private because Egysoroban App is a commercial product. A walkthrough or private access can be provided on request.

---

## 📸 Inside the app

<div align="center">

| Welcome screen | Activity menu |
|:-:|:-:|
| <img src="images/01-welcome.png" alt="Welcome screen with student code login" width="420"> | <img src="images/02-home.png" alt="Activity menu with training modes" width="420"> |

</div>

The home menu offers several training modes, including **RASH A** and **RASH B** (abacus and speed drills), **Flash Mental**, **Red Numbers**, **Multiplication & Division**, and arcade-style practice games like **Pac-Man**.

<div align="center">

| Timed drill | Multiplication challenge |
|:-:|:-:|
| <img src="images/03-drill.png" alt="Timed addition drill with number pad and countdown" width="420"> | <img src="images/04-multiplication.png" alt="Multiplication challenge with timer" width="420"> |

</div>

Each drill runs against a **countdown timer** with a custom number pad, so students build both accuracy and speed.

---

## 📱 About the app

Egysoroban App is a mobile application that turns mental math practice into timed training and live competitions. It was built with Flutter and Dart from a single codebase for both iOS and Android, and deployed commercially with **Egy Soroban Academy**, an Egyptian education center. It onboarded **50+ active users on launch day**.

The app also powered a **national mental math championship** that brought together competitors from four centers, with live scoring handled end to end by the app.

---

## ✨ Key features

- ⏱️ **Timed mental math drills** that adapt as the student improves
- 🏆 **Live competitions and leaderboards** that update in real time
- 👤 **Secure accounts** with Firebase Authentication
- ☁️ **Instant sync** of scores and progress across every device
- 📊 **Progress tracking** so students and coaches can follow improvement
- 🥇 **Championship mode** used to run a real national tournament

---

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (one codebase, iOS and Android) |
| Language | Dart |
| Authentication | Firebase Authentication |
| Database | Firebase Realtime Database |
| State | Live sync across devices |

---

## 🏗️ How it works

```mermaid
flowchart TD
    A[📱 Flutter App<br/>iOS and Android] --> B[🔐 Firebase Auth]
    A --> C[☁️ Realtime Database]
    B --> D[Secure student accounts]
    C --> E[Live scores and leaderboards]
    C --> F[Progress tracking]
    E --> G[🏆 Championship mode]
```

1. A student signs in securely through **Firebase Authentication**.
2. They train with timed drills, or join a live competition.
3. Every score is written to the **Realtime Database** and syncs instantly.
4. Leaderboards update live on every device, with no refresh needed.
5. In championship mode, the same engine runs a full tournament across centers.

---

## 📈 Results

| Metric | Value |
|---|---|
| Users on launch day | **50+** |
| Platforms | **iOS and Android** |
| Education partner | **Egy Soroban Academy** |
| Real event powered | **A national championship across 4 centers** |

---

## 🔒 Source code

The source code is private, as Egysoroban App is a commercial product in active use. If you are a recruiter, mentor or collaborator and would like a walkthrough or private access, please reach out.

---

## 👤 Author

**Omar Ahmed Fawzy**, student developer from Cairo, Egypt.

- 🌐 Portfolio: https://omarahmedfawzy7352.github.io/My-Profile-/
- 💻 GitHub: https://github.com/omarahmedfawzy7352

<div align="center">

*Built with Flutter, Dart and Firebase.*

</div>
