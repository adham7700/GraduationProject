# 🤟 Arabic Sign Language (ArSL) Recognition & Translation

A full-stack **Django** web application for real-time **Arabic Sign Language (ArSL)** recognition and text-to-sign translation, built as a Computer Science Graduation Project (Ain Shams University) and published at **NILES 2024**.

---

## ✨ Key Features

- **Real-Time Sign Language Recognition (`/predict/`, `/video_feed`, `/get_result`)**
  - Captures live webcam frames via **OpenCV** and extracts 258 body/hand keypoints per frame (33 pose + 21 left hand + 21 right hand landmarks) using **MediaPipe Holistic**.
  - Feeds 60-frame sequences into a **TensorFlow / Keras LSTM** model (`Dynamic.h5`) to recognize dynamic Arabic sign phrases (`الحمدللة`، `الا القاء`، `مساءالنور`، `شكرا`) with confidence thresholding (`0.8`).
  - Streams annotated video frames over MJPEG and exposes recognized phrases via JSON.
- **Arabic Text-to-Sign Translation (`/translate/`, `/translatee/`)**
  - Converts Arabic words and letters into sign-language video sequences by mapping tokens to video clips and concatenating them with **MoviePy**.
- **User Accounts & Profiles (`users`)**
  - Registration, login/logout, and user profiles with avatar upload, phone number, parent name, and notes.
- **Reports & Home Portal (`blog`)**
  - Landing page and login-protected reports view (`Report` model).

---

## 🛠️ Tech Stack

- **Backend & Web:** Python, Django, `django-crispy-forms`, `crispy-bootstrap4`, `django-phonenumber-field`
- **AI / Computer Vision:** TensorFlow / Keras (3-layer LSTM + Dense classifier), MediaPipe Holistic, OpenCV, NumPy
- **Video Processing:** MoviePy
- **Frontend:** HTML, CSS, Bootstrap, JavaScript

---

## 📁 Project Structure

```text
GP/
├── GraduationProject-main/
│   ├── README.md
│   └── project1/
│       ├── manage.py
│       ├── detection/        # Real-time MediaPipe + LSTM recognition & text-to-sign translation
│       │   ├── camera.py     # VideoCamera, MediaPipe keypoint extraction & LSTM inference
│       │   ├── views.py      # Video streaming, prediction API & MoviePy translation
│       │   ├── urls.py
│       │   ├── model/        # Trained Keras weights (Dynamic.h5)
│       │   └── templates/
│       ├── blog/             # Home page, reports & static assets
│       └── users/            # Authentication & user profile management
└── doc.txt
```

---

## 🚀 Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/adham7700/GP.git
   cd GP/GraduationProject-main/project1
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install django django-crispy-forms crispy-bootstrap4 django-phonenumber-field django-phonenumbers
   pip install opencv-python mediapipe tensorflow==2.12.0 numpy moviepy
   ```

4. **Update local file paths (if needed)**
   - In `detection/camera.py`, update the `model.load_weights(...)` path to point to `detection/model/Dynamic.h5` on your machine.
   - In `detection/views.py`, update `images_folder` to point to `blog/static/videos` on your machine.

5. **Run migrations & start the server**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   python manage.py runserver
   ```
