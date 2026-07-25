# Voice-to-Animated Talking Avatar Generator 🎬🤖

An end-to-end Full-Stack AI application that animates a custom portrait photo based on an uploaded/recorded voice clip using SadTalker & FastAPI.

## 🚀 How to Run the Project

### 1. Backend Setup (Google Colab T4 GPU)
1. Open the `colab_backend.ipynb` file in Google Colab.
2. Insert your `NGROK_AUTH_TOKEN`.
3. Run all cells to launch the FastAPI server and generate your public Ngrok URL.

### 2. Frontend Setup
1. Open `index.html`.
2. Update the `API_BASE` variable with your generated Ngrok URL:
   ```javascript
   const API_BASE = "[https://your-ngrok-url.ngrok-free.dev](https://your-ngrok-url.ngrok-free.dev)";
