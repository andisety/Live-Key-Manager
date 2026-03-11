# Live-Key-Manager
# Mobile Stream Key Companion 📱

A lightweight Android utility application designed to help authorized creators seamlessly retrieve their RTMP URL and Stream Key via the official Streamlabs API for desktop broadcasting.

## 📖 About The Project

Many content creators, affiliate marketers, and VTubers operate on budget-friendly or entry-level PC hardware. Running heavy, official broadcasting software can often cause CPU bottlenecks, frame drops, and ultimately ruin the live stream quality. 

**Mobile Stream Key Companion** solves this friction. By acting as a secure mobile bridge, it allows creators to fetch their approved stream credentials directly from their phones. This enables them to use highly optimized and lightweight desktop software like **OBS Studio**, reserving their PC's CPU and RAM entirely for the stream's visual quality and camera rendering.

## ✨ Key Features

* **Secure OAuth 2.0 Login:** Authenticates directly via the official Streamlabs authorization page. The app never sees, asks for, or stores your passwords.
* **Instant Extraction:** Fetches the `rtmp_url` and `stream_key` with a single tap.
* **Easy Clipboard Copy:** Quickly copy the credentials to send to your PC workstation.
* **Native Performance:** Built natively for Android, ensuring a smooth and responsive experience without draining the battery.

## ⚠️ Prerequisites (Strictly Enforced)

This application is a workflow productivity tool, **NOT** a bypass tool. To use this application, users **MUST** meet the following criteria:
1. Have an active TikTok account.
2. Already be officially approved for **Streamlabs TikTok LIVE access**. 
*(If your account does not have official API access granted by Streamlabs, this app will not generate a stream key).*

## 🛠️ Technical Stack

This project is built using Modern Android Development (MAD) standards:
* **Language:** Kotlin
* **Architecture:** MVVM (Model-View-ViewModel)
* **Networking:** Retrofit2 & OkHttp3
* **Concurrency:** Kotlin Coroutines & Flow
* **Security:** Native Android WebView for secure OAuth Callback interception.

## 🔒 Privacy & Security Policy

As a client-side only application, **we do not operate our own backend servers.** * We do not collect, intercept, store, or sell any personal user data.
* The OAuth Access Token provided by Streamlabs is stored locally and securely on the user's device using Android's encrypted storage preferences.
* All network requests are made directly between the user's device and the official Streamlabs API endpoints.
