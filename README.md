# Jarvis Voice Assistant 🗣️🤖

A simple **AI-powered desktop voice assistant** built in Python. Jarvis can perform tasks like opening websites, searching Wikipedia, playing music, telling the time, sending emails, and more—all through **voice commands**.

---

## 🚀 Features

* 🎤 **Speech Recognition**: Listens to user commands using `speech_recognition`.
* 🔊 **Text-to-Speech**: Speaks responses using `pyttsx3`.
* 📖 **Wikipedia Search**: Fetches summaries for quick answers.
* 🌐 **Open Websites**: Launch YouTube, Google, Stack Overflow, etc.
* 🎶 **Play Music**: Opens and plays local music files.
* ⏰ **Time Query**: Tells the current time.
* 💻 **Open Applications**: Launches VS Code (customizable).
* 📧 **Send Emails**: Send emails via Gmail SMTP.

---

## 🛠️ Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/jarvis-voice-assistant.git
   cd jarvis-voice-assistant
   ```

2. Install dependencies:

   ```bash
   pip install pyttsx3 SpeechRecognition wikipedia
   ```

3. (Optional) For email functionality, enable **less secure apps** in your Gmail account (or use an app password if 2FA is enabled).

---

## ▶️ Usage

Run the script:

```bash
python jarvis.py
```

Jarvis will:

* Greet you depending on the time of day.
* Wait for your voice command.
* Perform the task (e.g., *“Open YouTube”, “Search Wikipedia for Python”, “Play music”*).

---

## 📂 Project Structure

```
jarvis-voice-assistant/
│── jarvis.py        # Main script
│── README.md        # Documentation
```

---

## ⚡ Example Commands

* **“Open YouTube”** → Opens YouTube in browser.
* **“Search Wikipedia Python programming”** → Reads a short summary.
* **“Play music”** → Plays the first song in your music directory.
* **“What’s the time”** → Tells the current time.
* **“Email to Harry”** → Sends an email to a predefined address.

---

## 🛡️ Disclaimer

This project is for **educational purposes only**.
If using the email feature, be careful with storing your Gmail credentials. For security, prefer using environment variables or encrypted key storage.

---

## 📌 Future Improvements

* Add **custom commands** support.
* Integrate with **APIs** (weather, news, reminders).
* Add **GUI interface**.
* Improve **speech accuracy** with advanced NLP models.

