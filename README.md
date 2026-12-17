<h1 align="center">📸 Face Recognition Attendance System</h1>

<p align="center">
  <b>Attendance, recorded by a face.</b><br>
  A real-time webcam system that recognizes enrolled students and logs their attendance automatically.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Jupyter-F37726?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

---

## ✨ How It Works

1. **Enroll** — student photos live in `Images/` (named by student ID). `EncodeGenerator.py` computes face encodings for each photo, uploads the images to Firebase Storage, and saves the encodings to `EncodeFile.p`.
2. **Recognize** — `main.py` opens the webcam and compares live faces against the saved encodings.
3. **Record** — a match marks the student present in the Firebase Realtime Database (`Students` node: name, major, standing, total attendance, last attendance time), with on-screen status cards from `Resources/modes/`.
4. **Quit** — press **`q`** to close the program.

## 🗂️ Repository Structure

```text
Face_Recognition_Attendance/
├── main.py                     # Real-time webcam recognition + attendance logging
├── EncodeGenerator.py          # Build face encodings from Images/, upload to Storage
├── AddDataToDatabase.py        # Seed sample student records into Firebase DB
├── EncodeFile.p                # Saved face encodings (generated — regenerate locally)
├── Images/                     # Enrolled student photos, named by ID (e.g. 90364.jpg)
├── Resources/
│   ├── background.png          # UI overlay background
│   ├── welcome.png             # Welcome screen
│   └── modes/                  # Status-card images (1.png … 4.png)
├── students_data.csv           # Exported student records
├── json2csv/                   # Utility + DB export → CSV conversion
├── AI-Models/                  # Separate experiment: face detection/classification
│   ├── face-recognition.ipynb  #   MTCNN detection on the Yale/hybrid face datasets
│   ├── face_detection.ipynb
│   ├── data/                   #   15-class train/test image sets
│   └── hybrid_dataset/         #   Subject images (lighting/expression variations)
└── Bug_Report.xlsx
```

## 🚀 Run It

**Prerequisites:** a webcam, Python 3.10+, and your own Firebase project.

```bash
pip install opencv-python face-recognition cvzone firebase-admin numpy pillow
```

1. **Configure Firebase (your own project):** place *your* service-account key at `./serviceAccountKey.json` (the path the scripts expect) and set your project’s `databaseURL`/`storageBucket` in `main.py`, `EncodeGenerator.py`, and `AddDataToDatabase.py`.
2. **(Optional) Seed demo students:** run `python AddDataToDatabase.py`.
3. **Generate encodings** for the photos in `Images/`: `python EncodeGenerator.py` (produces `EncodeFile.p`).
4. **Run the attendance system:** `python main.py` — press **`q`** to quit.

> [!WARNING]
> **Keep service-account keys private.** `serviceAccountKey.json` is a Firebase admin credential — never commit a real private key to a public repository. If a key was ever exposed, rotate/revoke it in Google Cloud Console immediately, and keep local keys in untracked files (add them to `.gitignore`).

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Vision | OpenCV (webcam/frames), `face_recognition` (encodings), CvZone |
| Database & storage | Firebase Realtime Database + Firebase Storage (`firebase-admin`) |
| Experiment notebooks | Jupyter, MTCNN face detection, scikit-learn, pandas, matplotlib/seaborn |
| Data | `Images/` enrollments, `EncodeFile.p`, `students_data.csv` |

---

<p align="center"><sub>Real-time face-recognition attendance — OpenCV · Firebase</sub></p>
