
# Face Recognition Using Python and OpenCV

A real-time face recognition system built using Python, OpenCV, and the face_recognition library. The application uses a webcam to detect faces and identify known people by comparing their facial encodings.

## Features

- Real-time face detection using a webcam.
- Face recognition using facial encodings.
- Recognition of multiple registered people.
- Unknown face detection.
- Adjustable face-matching tolerance.
- Face detection using the HOG model.

## Technologies Used

- Python
- OpenCV
- face_recognition
- NumPy

## Project Structure

```text
Face_recognisation/
│
├── known_faces/
│   ├── Person_1/
│   └── Person_2/
│
├── face_recognition_cam.py
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/pradyumn-cyber/Face_recognisation.git
```

### 2. Navigate to the project directory

```bash
cd Face_recognisation
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Adding Known Faces

1. Create a folder named `known_faces`.
2. Inside it, create a separate folder for each person.
3. Add clear face images inside the corresponding folders.

Example:

```text
known_faces/
├── Pradyumn/
│   ├── image1.jpg
│   └── image2.jpg
│
└── Person_2/
    ├── image1.jpg
    └── image2.jpg
```

The folder name is used as the person's recognized name.

## Running the Project

Run the following command:

```bash
python face_recognition_cam.py
```

The webcam will start automatically.

- A green rectangle indicates a detected face.
- The person's name appears when a known face is recognized.
- Unknown faces are displayed as `Unknown`.
- Press **Q** to close the application.

## Configuration

You can adjust these settings in `face_recognition_cam.py`:

```python
TOLERANCE = 0.5
MODEL = "hog"
```

- **TOLERANCE:** Controls how strict face matching is. A lower value means stricter matching.
- **MODEL:** Uses HOG for face detection. It is suitable for CPU-based systems.

## Future Improvements

- Register new faces through the webcam.
- Store recognition history with timestamps.
- Build a graphical user interface.
- Display face-matching confidence or distance.
- Add an unknown-face monitoring dashboard.

## Privacy Notice

Use face images only with the knowledge and permission of the people concerned. Keep personal face images private and do not upload them publicly without permission.

## Author

**Pradyumn**

GitHub: https://github.com/pradyumn-cyber

---

If you find this project useful, consider giving the repository a star!
