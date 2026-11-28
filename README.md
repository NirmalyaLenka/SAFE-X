# SAFE-X 🦺

### AI-Assisted Worker PPE Compliance Monitoring Using RFID and Computer Vision

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![YOLO](https://img.shields.io/badge/Computer%20Vision-YOLO11-111827)](https://docs.ultralytics.com/) [![OpenCV](https://img.shields.io/badge/Vision-OpenCV-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/) [![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/) [![RFID](https://img.shields.io/badge/Identity-RFID-0F766E)](https://www.nxp.com/products/rfid-nfc)

SAFE-X is an engineering prototype designed to help monitor personal protective equipment (PPE) compliance in industrial environments such as factories, construction sites, and warehouses.

The project combines **RFID-based worker identification** with **YOLO11n computer vision** to identify workers, detect PPE-related objects, and support the review of potential safety violations.

The goal is to make PPE inspections more organized, traceable, and easier to review.

> **Project status:** Prototype under development. RFID identification has been tested, and the object-detection model has recorded evaluation results. Reliable real-time linking of worker identity to PPE status is still being developed.

---

## 🎯 What Problem Does SAFE-X Solve?

Workers in industrial environments may be required to wear safety helmets, reflective vests, and other protective equipment.

Manual inspections can be repetitive and difficult to monitor continuously. Camera-based detection alone also does not tell supervisors which registered worker is being inspected.

SAFE-X explores how two technologies can work together:

* **RFID:** Identifies a registered worker using an RFID card.
* **Computer vision:** Detects people and PPE-related objects in camera frames.
* **Dashboard:** Provides an interface for displaying worker information and inspection data.

The intended result is a system that helps supervisors identify cases that may require further inspection.

## ⚙️ How It Works

```text
       RFID CARD                     CAMERA
           |                            |
           v                            v
     MFRC522 Reader                Video Frames
           |                            |
           v                            v
     ESP8266 NodeMCU                  OpenCV
           |                            |
           v                            v
       TCP/IP Message                 YOLO11n
           |                            |
           v                            v
      Worker Profile               PPE Detections
           |                            |
           +-------------+--------------+
                         |
                         v
               PPE Decision Logic
                         |
                         v
                 Streamlit Dashboard
                         |
                         v
                Review and Monitoring
```

**Note:** The complete worker-to-PPE decision pipeline is the intended architecture. Reliable real-time integration of the two branches remains under development.

## ✨ Key Features

* RFID-based identification of registered workers.
* Worker profiles stored in a JSON file.
* Configurable PPE requirements for each worker.
* YOLO11n object detection for five PPE-related classes.
* Camera-frame processing using OpenCV.
* A Streamlit dashboard for monitoring.
* TCP/IP communication between the ESP8266 and Python application.
* Model evaluation using precision, recall, and mean Average Precision (mAP).
* Support for further development of inspection records and review workflows.

## 🧠 AI Model

SAFE-X uses **YOLO11n**, a lightweight object-detection model from Ultralytics.

The model has five configured classes:

| Class      | Purpose                                     |
| ---------- | ------------------------------------------- |
| `person`   | Detects people                              |
| `helmet`   | Detects safety helmets                      |
| `nohelmet` | Detects the labeled missing-helmet category |
| `vest`     | Detects safety vests                        |
| `novest`   | Detects the labeled missing-vest category   |

These are the model's configured labels. Actual detection quality depends on image conditions, training data, and the scene being monitored.

### Dataset

The previously audited dataset contains the following image counts:

| Split      |    Images |
| ---------- | --------: |
| Training   |     1,278 |
| Validation |       121 |
| Test       |        61 |
| **Total**  | **1,460** |

The test-label audit found no missing labels, empty label files, malformed bounding boxes, or invalid class IDs. Two exact duplicate image pairs were identified across the training and validation splits and should be removed before a future evaluation.

### Reported Model Evaluation

| Metric    | Reported result |
| --------- | --------------: |
| Precision |           92.1% |
| Recall    |           88.0% |
| mAP@50    |           92.6% |
| mAP@50–95 |           68.5% |

These are recorded model-evaluation results; the exact evaluation split should be confirmed from the saved training and evaluation files.

**Important:** These metrics describe object-detection performance, not the accuracy of the complete SAFE-X application. In particular, the reported `nohelmet` recall is 75.6%, so missing-helmet detection requires further improvement.

## 🛠️ Technologies Used

### Hardware

* ESP8266 NodeMCU
* MFRC522 RFID reader
* RFID cards or tags
* Camera or smartphone-based IP camera
* Laptop for computer vision and dashboard processing

### Software

* Python
* Ultralytics YOLO11n
* OpenCV
* Streamlit
* Pandas
* TCP/IP sockets
* JSON
* Arduino IDE

## 📁 Repository Structure

The current Git tree is small; several folders shown in earlier development notes are local-only and are not tracked here.

~~~text
SAFE-X/
├── data/
│   └── workers.json          # Worker profiles and RFID UID-like keys
├── safe_x_dashboard.py       # Streamlit UI, camera inference, TCP RFID listener
├── validate_safe_x.py       # Interactive webcam inference/capture utility
├── test_two_cameras.py       # Webcam + configured phone-stream check
├── clean_ppe_dataset.py      # Copies/normalizes a local PPE dataset
├── evaluate_safe_x.py        # Evaluates a locally trained model on a test split
├── requirements.txt          # Pinned ML environment (CUDA 12.6 PyTorch build)
├── yolo11n.pt                # Generic pretrained weights, not the custom PPE model
├── bus.jpg
├── debug_webcam.jpg
├── .gitignore
└── README.md
~~~

The repository does **not** currently track a src/ directory, the PPE dataset folders, a custom best.pt model, or an ESP8266 Arduino sketch/pinout. Dataset and model paths used by the helper scripts refer to files from the development machine and must be configured locally.

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or a compatible version for the pinned packages.
- Git, if cloning the repository.
- A webcam or a reachable IP-camera stream for vision checks.
- A trained SAFE-X PPE model compatible with the five class labels documented above.
- Optional ESP8266/NodeMCU + MFRC522 hardware and matching firmware for RFID input. Firmware and wiring assignments are not included in this repository.

### 1. Clone and create an environment

~~~powershell
git clone https://github.com/NirmalyaLenka/SAFE-X.git
cd SAFE-X
python -m venv .venv
.\.venv\Scripts\Activate.ps1
~~~

On macOS/Linux, activate with source .venv/bin/activate. If PowerShell blocks activation, use the environment's Python executable directly rather than changing system-wide execution policy just for this project.

### 2. Install dependencies

The checked-in requirements.txt pins a CUDA 12.6 PyTorch/torchvision build. On a compatible environment, install the pinned packages using the matching official PyTorch wheel source, then add the dashboard packages that are not listed in requirements.txt:

~~~powershell
python -m pip install --upgrade pip
python -m pip install --extra-index-url https://download.pytorch.org/whl/cu126 -r requirements.txt
python -m pip install streamlit streamlit-autorefresh
~~~

These commands are documented but were not executed as part of this README review. For CPU-only systems or a different operating system/Python/CUDA combination, use the [official PyTorch installation selector](https://pytorch.org/get-started/locally/) and choose a compatible local environment; the checked-in CUDA pins are not a portable CPU-install guarantee.

### 3. Configure model and camera paths

Before starting the dashboard, review the constants near the top of safe_x_dashboard.py:

- ROOT must point to this checkout so the dashboard can find data/workers.json.
- MODEL_PATH must point to your trained PPE best.pt weights. The tracked yolo11n.pt is generic pretrained weights and is not a substitute for the custom PPE model.
- PHONE_URL must point to your own camera stream if you select the mobile-camera option.

The helper scripts have separate hard-coded paths: validate_safe_x.py has its own model path, test_two_cameras.py has its own phone URL, and the dataset/evaluation scripts expect local dataset folders and model files that are not tracked. Configure each script independently before using it.

### 4. Review worker data before running

Inspect data/workers.json and replace the checked-in worker records and card-UID-like keys with synthetic test values unless you have explicit authorization to use them. Do not commit real employee details, RFID identifiers, or production inspection data to a public repository.

### 5. Start the dashboard

From the repository root:

~~~powershell
python -m streamlit run safe_x_dashboard.py
~~~

Open the local URL printed by Streamlit (commonly http://localhost:8501). The dashboard also starts an RFID TCP listener on 0.0.0.0:8765, which binds on all network interfaces. Use it only on a trusted test network, restrict port access with your firewall, and never expose the listener or dashboard directly to the public internet. Stop the dashboard to release its camera and listener resources.

### Optional utilities

- python validate_safe_x.py opens the laptop webcam; press **Space** to run inference and save an annotated image under validation_results/, or **Q** to quit. Configure its separate MODEL_PATH first.
- python test_two_cameras.py opens both camera windows and uses its own PHONE_URL; press **Q** to quit.
- clean_ppe_dataset.py expects a local datasets/ppe_compliance dataset and creates datasets/ppe_compliance_clean. It exits if the destination already exists; review its source and destination paths before running.
- evaluate_safe_x.py expects a local test dataset YAML and trained weights at its configured paths, and writes evaluation outputs under runs/. These assets are not included in a fresh clone.

## 🔌 Hardware and Network Workflow

1. Confirm the exact ESP8266/NodeMCU and MFRC522 board variants, supply voltage, logic levels, and wiring from their own documentation.
2. Use only firmware you have independently verified; this repository does not contain an Arduino sketch, GPIO pin table, or wiring diagram.
3. Make the sender's TCP destination match the dashboard host and port 8765, and confirm its UID message format matches the receiver before connecting.
4. Test RFID input and camera inference separately with synthetic worker records before attempting an integrated demonstration.
5. Treat every model output as a candidate for human review, not proof of PPE compliance.

No build, automated test, live-camera test, or physical hardware test was performed during this documentation update.

## 📊 Current Development Status

| Component                                    | Status                                |
| -------------------------------------------- | ------------------------------------- |
| RFID card reading                            | Tested                                |
| Registered worker lookup                     | Tested                                |
| Python TCP receiver                          | Tested                                |
| YOLO11n model evaluation                     | Results available                     |
| Streamlit dashboard                          | Runs locally                          |
| Real-time camera-to-worker PPE association   | Needs further integration and testing |
| Reliable end-to-end PPE compliance decisions | Not yet established                   |

## 🔭 Future Improvements

* Improve detection of missing helmets and vests.
* Remove duplicate images from dataset splits and repeat evaluation.
* Expand the dataset to cover different lighting, camera angles, distances, and occlusion.
* Stabilize live video processing and worker-to-detection association.
* Add consistent, timestamped inspection records.
* Add an appropriate manual-review workflow for uncertain cases.
* Improve RFID security and protect worker data.
* Measure inference speed and system latency on the target hardware.
* Conduct more extensive field testing before practical deployment.

## ⚠️ Limitations and Safety Notice

SAFE-X is an experimental engineering prototype, not a certified workplace safety system.

Computer vision can miss objects or misclassify them. An absent `nohelmet` detection does not prove that a worker is wearing a helmet. Camera failures, network interruptions, identity mismatches, and environmental conditions may affect results.

All uncertain or potentially non-compliant cases should be handled through an appropriate human-review process. Do not rely on this prototype as the sole method of enforcing PPE requirements or protecting workers.

## 📚 References

1. [Ultralytics YOLO11 Documentation](https://docs.ultralytics.com/models/yolo11/)
2. [Ultralytics Model Performance Metrics](https://docs.ultralytics.com/guides/yolo-performance-metrics/)
3. [OpenCV VideoCapture Documentation](https://docs.opencv.org/4.x/d8/dfe/classcv_1_1VideoCapture.html)
4. [Streamlit Documentation](https://docs.streamlit.io/get-started)
5. [MFRC522 Arduino RFID Library](https://github.com/miguelbalboa/rfid)
6. [OSHA — Personal Protective Equipment in Construction](https://www.osha.gov/personal-protective-equipment/construction)

## 👨‍💻 Author

**Nirmalya Lenka**

GitHub: [@NirmalyaLenka](https://github.com/NirmalyaLenka)

---

*SAFE-X — Exploring a more traceable and reviewable approach to PPE monitoring through embedded systems and computer vision.*


---

## Maintenance & Audit

- **Audit date:** 11 November 2026
- **Documentation status:** README reviewed and audit record added on this date.
- **Scope and evidence:** This is a documentation-level maintenance pass. It does not establish that source code compiles, dependencies are current, security has been tested, or runtime behavior has been verified.
- **Code and tests:** No new functional code changes or test results are claimed by this README update. Run project-specific build, test, and security checks before relying on the project.
- **Maintenance baseline:** Documentation status recorded through 11 November 2026; revisit setup instructions, dependencies, security, known limitations, and tests when the project changes.

## Contact

Maintained up to 25 November 2026.

If you encounter any problems, please contact [carmodbhai@gmail.com](mailto:carmodbhai@gmail.com).
