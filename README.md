# URBAN EYES

### AI-Powered Road Condition Monitoring and Pothole Detection System

**Theme:** Protecting Two-Wheeler Riders and Pedestrians
**Domain:** Artificial Intelligence | Internet of Things | Smart Cities | Road Safety
**Institution:** Loyola-ICAM College of Engineering and Technology, Chennai
**Project:** Urban Eyes – Smart Chennai City Survey

---

## 1. Theme and Problem

### Problem Statement

Road infrastructure plays a critical role in ensuring public safety. Poorly maintained roads, potholes and road cracks create significant risks for motorists, particularly two-wheeler riders and pedestrians.

According to the statistics presented in our project presentation, two-wheeler occupants accounted for 46.2% of road deaths in 2024, while pedestrians accounted for 20.6%. Together, these groups represented more than two-thirds of road fatalities.

The presentation also cites 9,438 deaths due to pothole-related accidents between 2020 and 2024, based on reported Ministry of Road Transport and Highways data.

### Identified Problem

There is a lack of specialised systems capable of continuously detecting and tracking road quality in real time across urban road networks.

Existing road inspection methods primarily depend on:

- Manual road inspections.
- Public complaints and reports.
- Periodic maintenance surveys.

These approaches are often time-consuming, inefficient and unable to provide continuous monitoring of extensive road networks.

Water-filled potholes and damaged road surfaces can also be difficult for road users to identify, especially during adverse weather conditions.

### Our Objective

To develop an AI-powered and IoT-enabled road monitoring system that automatically detects potholes, captures road conditions and records their geographical locations.

The system aims to improve road maintenance efficiency, support faster identification of damaged roads and contribute to safer urban transportation.

---

## 2. Solution Overview

### What We Created

URBAN EYES is an AI-based road condition monitoring system that combines computer vision, embedded processing, GPS and motion sensing to identify road damage.

The proposed solution uses cameras and Raspberry Pi devices installed on government buses, particularly Metropolitan Transport Corporation (MTC) buses in Chennai.

Instead of deploying separate vehicles exclusively for road inspection, URBAN EYES utilises the existing public transportation network as a mobile road-monitoring platform.

### What It Does

1. Detects potholes while government buses travel along roads.
2. Automatically captures road images using cameras.
3. Identifies potholes using a YOLOv5s object detection model.
4. Records geographical coordinates using GPS.
5. Uses accelerometer information to identify road-surface disturbances.
6. Sends road damage information to a centralised monitoring platform.
7. Provides visualisation of detected road damage through a web dashboard.

### Target Users

- Greater Chennai Corporation (GCC).
- Metropolitan Transport Corporation (MTC).
- Municipal corporations and road maintenance departments.
- Government transportation authorities.
- Urban infrastructure and smart city management organisations.

### Proposed Deployment

The initial deployment concept focuses on MTC buses operating across Chennai.

The system can subsequently be expanded to other government transportation networks across Tamil Nadu.

---

## 3. How It Works

### System Architecture

URBAN EYES consists of an edge-based hardware module, an AI detection system, location tracking, motion sensing and a centralised monitoring dashboard.

### A. Image Acquisition

The Raspberry Pi Camera Module 2 captures images of the road while the vehicle is moving.

These images provide the visual input required for pothole detection.

### B. AI-Based Pothole Detection

A YOLOv5s object detection model is trained using a pothole dataset prepared through Roboflow.

The model processes captured road images and identifies potholes by generating bounding boxes and confidence scores.

Model training is performed using Google Colab.

### C. GPS-Based Location Tracking

A GPS module provides geographical coordinates associated with detected road damage.

This allows the system to associate pothole detections with specific road locations rather than simply recording images.

### D. Motion-Based Detection

An MPU6050 accelerometer and gyroscope module measures vehicle motion and acceleration.

Changes in vertical acceleration can provide additional information about road disturbances and complement camera-based detection.

Typical patterns considered include:

- **Pothole:** A downward disturbance followed by an upward impact.
- **Speed breaker:** An upward disturbance followed by a downward movement.

### E. Data Transmission

The collected detection information is transmitted to the monitoring platform through network connectivity.

The proposed deployment architecture includes 4G/5G connectivity for transmitting road damage information to the central system.

### F. Centralised Dashboard

The web dashboard provides a consolidated view of road conditions through:

**1. Global Dashboard**

- Overview of detected road damage.
- Severity distribution.
- Route-wise distribution.

**2. Live Detection Feed**

- Detection reference.
- Timestamp.
- Bus route.
- Geographical coordinates.
- Confidence score.
- Severity classification.
- Detection status.

**3. Geospatial Map**

- Geographical distribution of detected potholes.
- Location-based visualisation of road damage.

**4. GCC Command Centre**

- Proposed administrative monitoring interface for road maintenance authorities.

### Technology Stack

| Component           | Technology                   |
| ------------------- | ---------------------------- |
| Processing unit     | Raspberry Pi 4               |
| Camera              | Raspberry Pi Camera Module 2 |
| GPS                 | NEO-6M GPS module            |
| Motion sensing      | MPU6050                      |
| AI model            | YOLOv5s                      |
| Dataset preparation | Roboflow                     |
| Model training      | Google Colab                 |
| Programming         | Python                       |
| Web hosting         | Render                       |
| Communication       | Proposed 4G/5G connectivity  |

---

## 4. Setup and Run

### Hardware Requirements

The URBAN EYES prototype consists of:

- Raspberry Pi 4.
- Raspberry Pi Camera Module 2.
- NEO-6M GPS module.
- MPU6050 accelerometer and gyroscope.
- Power bank with USB output.
- 60W USB cable.
- FFC cable.
- Customised 3D-printed enclosure.
- Connecting wires and supporting accessories.

### Hardware Assembly

1. Prepare the Raspberry Pi 4 as the central processing unit.
2. Connect the Raspberry Pi Camera Module 2 to the camera interface.
3. Connect the GPS module to the Raspberry Pi.
4. Connect the MPU6050 through the I²C interface.
5. Power the Raspberry Pi using a suitable power bank.
6. Verify camera operation, GPS data reception and sensor communication.

### Software Setup

The following is the general setup workflow. Update filenames and commands to match the actual submitted repository.

**Step 1 – Clone the repository**

```bash
git clone https://github.com/SteveGodwin-007/urban-eyes.git
cd urban-eyes
```

**Step 2 – Create a virtual environment**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Step 3 – Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4 – Configure the hardware**

Enable the Raspberry Pi camera and required communication interfaces.

Verify that the camera, GPS and MPU6050 are functioning correctly.

**Step 5 – Configure the trained model**

Place the trained YOLOv5s model weights in the designated model directory and configure the application to access them.

**Step 6 – Run the application**

```bash
python main.py
```

### Web Application

**Live Dashboard:**

[https://urban-eyes-9tut.onrender.com/](https://urban-eyes-9tut.onrender.com/)

The dashboard provides the interface for visualising detection information and geographical road damage records.

---

## 5. Data or Components

### Hardware Components

| Component                    | Function                        |    Quantity |
| ---------------------------- | ------------------------------- | ----------: |
| Raspberry Pi 4               | Main processing unit            |           1 |
| Raspberry Pi Camera Module 2 | Road image acquisition          |           1 |
| NEO-6M GPS module            | Geographical location tracking  |           1 |
| MPU6050                      | Motion and acceleration sensing |           1 |
| Power bank                   | Portable power supply           |           1 |
| 60W USB cable                | Power connectivity              |           1 |
| FFC cable                    | Hardware connectivity           |           1 |
| Customised 3D-printed case   | Hardware enclosure              |           1 |
| Connecting wires             | Hardware interfacing            | As required |

### Software Components

| Technology      | Application                    |
| --------------- | ------------------------------ |
| Python          | Application development        |
| YOLOv5s         | Pothole object detection       |
| Google Colab    | AI model training              |
| Roboflow        | Dataset preparation            |
| OpenCV          | Image processing               |
| NumPy           | Numerical operations           |
| Raspberry Pi OS | Embedded operating environment |
| Render          | Web application hosting        |

### Dataset

A pothole detection dataset obtained through Roboflow was used for training the YOLOv5s object detection model.

The dataset enables the model to recognise potholes from road images.

The trained model is subsequently used to identify potholes in newly captured road images.

### Dataset Information

The dataset documentation should include:

- Dataset source and URL.
- Number of images.
- Training, validation and testing split.
- Detection classes.
- Model training configuration.

### Bill of Materials (BOM)

The following table presents the hardware procurement costs based on the project invoice dated 15 July 2026. The Raspberry Pi Camera Module 2 and MPU6050 prices are based on online retail references.

| Hardware Component                                  | Quantity | Price (INR, excluding GST) |
| --------------------------------------------------- | -------: | -------------------------: |
| Raspberry Pi                                        |        1 |                  ₹7,584.75 |
| Power bank with USB                                 |        1 |                  ₹1,398.31 |
| 60W USB cable                                       |        1 |                    ₹326.27 |
| Dhruvpro NEO-6M GPS module                          |        1 |                    ₹446.61 |
| FFC cable, 1 sq. mm                                 |        1 |                    ₹351.69 |
| Customised 3D-printed case                          |        1 |                    ₹659.32 |
| Raspberry Pi Camera Module 2 (8MP)                  |        1 |                  ₹1,438.98 |
| MPU6050 (GY-521) accelerometer and gyroscope module |        1 |                    ₹155.00 |
| **Total Component Cost**                  |    **8** |             **₹12,360.93** |

---

## 6. Results

### A. YOLOv5s Model Performance

The pothole detection model was evaluated using standard object detection performance metrics.

The following results were obtained for the Standard YOLOv5s model.

| Evaluation Metric      | Standard YOLOv5s |
| ---------------------- | ---------------: |
| Precision              |       0.89 (89%) |
| Recall                 |       0.84 (84%) |
| mAP\@0.5               |       0.87 (87%) |
| mAP\@0.5:0.95          |       0.58 (58%) |
| F1-Score               |       0.86 (86%) |
| False Positive Rate    |       0.11 (11%) |
| False Negative Rate    |       0.16 (16%) |
| Inference Time / Image |          14.1 ms |
| Approximate FPS        |             70.9 |
| Model Parameters       |     7.01 Million |
| GFLOPs                 |             15.8 |
| Model Size             |          14.4 MB |

### B. Performance Analysis

The YOLOv5s model achieved a precision of 89% and recall of 84%, with an mAP\@0.5 of 87% on the evaluated dataset.

The model achieved an F1-score of 86%, demonstrating a balance between precision and recall.

With an inference time of approximately 14.1 milliseconds per image and a processing speed of around 70.9 FPS, the model demonstrates promising computational performance for road-image processing applications.

The model contains approximately 7.01 million parameters, requires 15.8 GFLOPs and has a model size of 14.4 MB.

### C. Hardware Prototype

The project includes a physical URBAN EYES module built around Raspberry Pi 4.

The prototype incorporates:

- Raspberry Pi 4.
- Raspberry Pi Camera Module 2.
- GPS module.
- MPU6050 motion sensor.
- Power bank.
- Customised 3D-printed enclosure.

### D. AI Detection Evidence

The project demonstration includes pothole detection outputs with bounding boxes and confidence scores.

The model identifies pothole regions in different road images, including damaged and water-affected road surfaces.

### E. Dashboard Results

The web application provides a monitoring interface with the following capabilities:

- **Global Dashboard:** Overview of recorded road damage and severity distribution.
- **Live Detection Feed:** Detection records with timestamps, route information, geographical coordinates, confidence values, severity and status.
- **Geospatial Map:** Visualisation of road damage locations.
- **GCC Command Centre:** Proposed administrative monitoring interface.

### F. Testing and Evaluation

The system can be evaluated under the following conditions:

| Scenario                | Evaluation                               |
| ----------------------- | ---------------------------------------- |
| Normal road             | Check for false detections               |
| Visible potholes        | Verify AI detection                      |
| Water-filled potholes   | Evaluate visual and motion-based sensing |
| Different road surfaces | Evaluate detection consistency           |
| Vehicle movement        | Evaluate accelerometer response          |
| GPS availability        | Verify location recording                |
| Network connectivity    | Verify data transmission                 |

### G. Limitations

- AI detection performance depends on image quality, lighting and dataset diversity.
- Water-filled potholes may be challenging to identify through computer vision alone.
- GPS accuracy can vary depending on satellite reception and environmental conditions.
- Accelerometer readings can be affected by vehicle speed, suspension and sensor mounting.
- Large-scale deployment requires testing across multiple routes and vehicles.
- Network interruptions can affect real-time data transmission.

---

## 7. Demo and Pitch Links

### Live Application

**URBAN EYES Dashboard**

[https://urban-eyes-9tut.onrender.com/](https://urban-eyes-9tut.onrender.com/)

### Source Code

**GitHub Repository:**

[https://github.com/SteveGodwin-007/urban-eyes](https://github.com/SteveGodwin-007/urban-eyes)

The repository contains the project source code and associated implementation resources.

### Working Prototype Demonstration

**Demo Video:**

[https://drive.google.com/file/d/1yUza4aOYIgdRMwdPV3elZjzipezNeSt5/view?usp=drivesdk](https://drive.google.com/file/d/1yUza4aOYIgdRMwdPV3elZjzipezNeSt5/view?usp=drivesdk)

The demonstration video includes project photographs, hardware prototype details and the working of the system.

### Pitch Deck

**Presentation:**

[https://drive.google.com/file/d/1yUza4aOYIgdRMwdPV3elZjzipezNeSt5/view?usp=drivesdk](https://drive.google.com/file/d/1yUza4aOYIgdRMwdPV3elZjzipezNeSt5/view?usp=drivesdk)

---

## 8. Team

### Project Team

URBAN EYES was developed by a team of four members from Loyola-ICAM College of Engineering and Technology, Chennai.

| Team Member  | Contribution                                                                                                                             |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Jaya Suriya  | Led the project team, coordinated development activities and managed the overall progress and execution of the project.                  |
| Tharshan     | Handled hardware development, component integration and interfacing of the Raspberry Pi, camera and sensors.                             |
| Steve Godwin | Worked on software development, YOLOv5s-based pothole detection, image processing and integration of the AI system with the application. |
| Aaron        | Managed project documentation, organised technical information and prepared the supporting reports and presentation materials.           |

### Institutional Support

**Institution:** Loyola-ICAM College of Engineering and Technology, Chennai.

**Project Support:** Government of Tamil Nadu grant.

### Acknowledgements

We sincerely acknowledge the support and guidance provided by our institution, mentors and project supporters.

We also acknowledge the platforms and technologies that supported the development of URBAN EYES, including Roboflow and Google Colab.

---

# URBAN EYES

**Making Roads Smarter, Safer and More Accountable.**
