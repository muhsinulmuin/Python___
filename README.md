# Python___ — Python Practice & Coursework Hub

All public Python practice code, notebooks, mini-projects, and Ostad course modules grouped cleanly in one place.

## Directory Structure

```text
Python___/
├── Practice/
│   ├── Mini-Projects/
│   │   └── eye_mouse.py                     # OpenCV + MediaPipe webcam eye-tracking mouse controller
│   ├── Snippets/
│   │   ├── kk.py                            # Right-triangle star pattern generator
│   │   └── muin.py                          # Incomplete loop sum snippet (see Code Notes)
│   ├── Python-Fundamentals/                 # Jupyter notebooks & assignment PDFs (01 & 02)
│   └── Ostad-Course/
│       ├── Assignments/                     # Module-01 through Module-13 assignments
│       └── Learning/                        # Class-02..06, Exam, Extra (Modules 02/03/06), Homework
└── _duplicates-to-delete/                   # Duplicate folders set aside for review & deletion
```

## Code Review & Notes

- **IDE & OS metadata cleaned:** Removed `.idea/` (PyCharm configuration) and `desktop.ini` (Windows metadata in Module 8) and added `.gitignore`.
- **`Practice/Snippets/muin.py`:** Contains a `NameError` (`total = (totalumber)` — `totalumber` is undefined; intended `total += number`).
- **`Practice/Snippets/kk.py`:** Minimal 3-line star pattern exercise (`rows` input without negative/zero validation).
- **`Practice/Ostad-Course/Learning/Extra/Module-06/Module_Sumary.py`:** Empty `0`-byte placeholder file (kept for completeness; filename typo `Sumary` -> `Summary`).
- **`Practice/Ostad-Course/Learning/Class-03-Expressions/type_converstion.py` & `Homework/C_4/lepear.py`:** Minor filename typos (`converstion` -> `conversion`, `lepear` -> `leap_year`).
- **`Practice/Mini-Projects/eye_mouse.py`:** Requires `opencv-python`, `mediapipe`, `pyautogui`, and an active webcam (`cv2.VideoCapture(0)`); note that `pyautogui.moveTo` moves the OS cursor immediately inside the frame loop (pressing `q` exits).
- **Duplicates isolated:** See [`_duplicates-to-delete/README.md`](_duplicates-to-delete/README.md) for duplicate folders set aside for deletion.