# 😷 Real-Time Face Mask Detector

### 🚩 Problem Statement
Manual monitoring of face mask compliance in public spaces is inefficient and prone to human error. There is a need for an automated, low-latency system that can detect faces in a live video stream and determine if a mask is being worn correctly.

### 🧠 The Approach
I developed a two-stage computer vision pipeline for real-time inference:
1.  **Face Detection:** Utilized **OpenCV’s Haar Cascades** (or SSD) to first locate the "Region of Interest" (the face) within a high-resolution video frame. This significantly reduces the computational load on the classifier.
2.  **Classification:** Trained a **MobileNetV2** architecture (using Transfer Learning) to classify the cropped face as "Mask" or "No Mask." MobileNetV2 was chosen for its lightweight nature, making it ideal for edge devices.
3.  **Stream Processing:** Integrated the model with a live webcam feed, implementing real-time bounding box annotations and visual alerts.



### 📊 Results
* **Accuracy:** Achieved **98% accuracy** on the validation set.
* **Performance:** Optimized the pipeline to run at **30+ FPS** (Frames Per Second) on a standard laptop CPU, ensuring no lag during live monitoring.

### 👤 Author
**Mithul Krishna Suresh** *2nd Year B.Tech CSE, NIT Bhopal*
