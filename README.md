# Breath Mirror

An interactive digital art experience where your **breath becomes fog** and your **hands reveal hidden reflections**.

Built using JavaScript, HTML5 Canvas, MediaPipe Hands, WebRTC, and the Web Audio API, Breath Mirror transforms your webcam into a virtual fogged mirror. Blow into your microphone to create condensation, use a pinch gesture to wipe the fog away, and capture your creation with a simple hand gesture.

---

## ✨ Features

- 🌫️ Breath detection using the microphone
- 🎨 Dynamic fog simulation
- ✋ Hand tracking powered by MediaPipe
- 👌 Pinch gesture to erase the fog
- 📷 Gesture-based photo capture
- 💾 Save captured images
- ↩️ Undo previous strokes
- 🧹 Clear the mirror and start over
- 🖥️ Fully browser-based — no installation required

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- HTML5 Canvas
- MediaPipe Hands
- WebRTC (Camera & Microphone)
- Web Audio API

---

## 🚀 Running the Project

Since the application requires camera and microphone permissions, it should be served through a local server or hosted online.

Clone the repository:

```bash
git clone https://github.com/your-username/breath-mirror.git
```

Navigate to the project folder:

```bash
cd breath-mirror
```

Start a local server.

For example:

```bash
python -m http.server
```

or use the VS Code **Live Server** extension.

Open your browser and visit:

```
http://localhost:8000
```

---

## 📂 Project Structure

```
breath-mirror/
│
├── index.html      # Redirects to the main experience
├── haze.html       # Main application
├── README.md
└── assets/         # (Optional images or resources)
```

---

## 🎮 How to Use

1. Allow camera and microphone permissions.
2. Blow gently into the microphone to create fog.
3. Pinch your thumb and index finger together to wipe the fog.
4. Make an **L shape with both hands** and hold it to trigger the camera.
5. Wait for the countdown.
6. Save your artwork from the gallery at the bottom.

---

## 💡 Inspiration

Breath Mirror explores the fleeting nature of human interaction with mirrors. Instead of touching a screen directly, users interact naturally through breathing and gestures, creating a calm and immersive digital experience.

---

## 📌 Notes

- Works best in modern Chromium-based browsers.
- Camera and microphone access are required.
- Good lighting improves hand tracking accuracy.

---

## 👩‍💻 Author

**Suraksha Chaudhary**

Computer Science Student | AI & Creative Developer

---

## 📜 License

This project is intended for educational and portfolio purposes.
