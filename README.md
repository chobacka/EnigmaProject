# 🔐 The Enigma Project

![.NET](https://img.shields.io/badge/.NET-10.0-purple)
![AWS](https://img.shields.io/badge/AWS-Elastic_Beanstalk-orange)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-blue)
![Discord](https://img.shields.io/badge/Integration-Discord-5865F2)

**The Enigma Project** is a secure encryption terminal hosted on the cloud. It started as a simple monolith application but evolved into a gamified "Cyber" platform with automated missions, real-time decryption challenges, and a robust CI/CD pipeline.

AWS Website:
http://enigmaapp-env.eba-bzpd3etd.eu-north-1.elasticbeanstalk.com/

## 🚀 Features

### V1.0: Enterprise Standard
- **Core Logic:** Custom encryption/decryption algorithms.
- **Cloud Hosting:** Fully deployed on **AWS Elastic Beanstalk**.
- **Clean UI:** Professional interface for standard users.

### V2.0 & V3.0: Hacker Mode (Current Version)
- **Retro Terminal UI:** Toggleable "Hacker Mode" with CRT scanlines and Matrix rain effects (HTML5 Canvas).
- **Audio Integration:** Ambient synthwave music and SFX.
- **Intercept Console:** A hidden console to decrypt intercepted signals.
- **Gamification:** Visual rewards (Animations) upon successful mission completion.

---

## ⚙️ Architecture & CI/CD

The project follows a strict **Git Flow** strategy (`feature` -> `dev` -> `main`) and utilizes **GitHub Actions** for full automation.

### 1. The Deployment Pipeline
Triggered automatically when code is pushed to the `main` branch.
1.  **Build:** Compiles the .NET 10 application.
2.  **Package:** Creates a deployment ZIP.
3.  **Deploy:** Uploads and deploys the version to **AWS Elastic Beanstalk (eu-north-1)**.
4.  **Notify:** Sends a success notification to the DevOps team via **Discord Webhook**.

### 2. The Daily Mission (Cron Job)
A scheduled workflow that runs every day at **08:00 UTC**.
1.  **Generate:** Creates a random "Secret Code" (e.g., "ATTACK AT DAWN").
2.  **Encrypt:** Calls the live AWS API to encrypt the secret.
3.  **Dispatch:** Posts the encrypted code to a dedicated **Discord Channel**.
    * *Challenge:* The developer must use the "Intercept Console" on the website to decode the message.

### Future Architecture (Decoupled)
*As per architectural analysis, future versions will separate concerns:*
- **Frontend:** Static hosting on **AWS S3** (HTML/JS/Assets).
- **Backend:** API logic remaining on **AWS Elastic Beanstalk**.
- **Communication:** HTTPS Fetch API.

---

## 🛠 Tech Stack

- **Backend:** C# .NET 10 (Minimal API)
- **Frontend:** HTML5, CSS3, JavaScript (Canvas for Matrix effects)
- **Cloud Provider:** Amazon Web Services (Elastic Beanstalk)
- **CI/CD:** GitHub Actions
- **Monitoring:** Discord Webhooks

---

## 💻 How to Run Locally

Prerequisites: [.NET SDK 10.0](https://dotnet.microsoft.com/download)

1. **Clone the repository**
   ```bash
   git clone [https://github.com/din-användare/EnigmaProject.git](https://github.com/din-användare/EnigmaProject.git)
   cd EnigmaProject

    Restore and Run
    Bash

    dotnet restore
    dotnet run

    Access the Terminal Open your browser and navigate to: http://localhost:5000

🕵️‍♂️ Usage (Hacker Mode)

    Click the "TOGGLE SECURE TERMINAL" button in the top right corner.

    Enjoy the music and Matrix rain.

    To complete a mission:

        Copy the code received in Discord.
        Example: XBUDI!ZPVS!CBDL

        Paste it into the "INTERCEPTED SIGNAL" box at the bottom.

        Click DECODE.

        Wait for the victory cat! 

📜 License

This project is created for educational purposes.
