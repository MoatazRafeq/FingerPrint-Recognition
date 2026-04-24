<p align="center">
  <img src="images/fingerprint.png" width="120"/>
</p>
#  Fingerprint Recognition System (MATLAB)

A biometric fingerprint recognition system implemented using **MATLAB Image Processing techniques**, supporting user enrollment and authentication through minutiae-based matching.

---

##  Project Overview
This project demonstrates the complete pipeline of a **fingerprint recognition system**, starting from raw fingerprint images and ending with identity verification.

It is designed as an educational and practical implementation to understand:
- Biometric authentication concepts
- Image preprocessing
- Feature extraction (minutiae)
- Pattern matching techniques

---

##  Key Features
- ✅ Fingerprint Enrollment
- ✅ Fingerprint Authentication
- ✅ Minutiae Extraction (Ridge Endings & Bifurcations)
- ✅ Noise filtering and false minutiae removal
- ✅ MATLAB Graphical User Interface (GUI)
- ✅ Local text‑based fingerprint database

---

##  System Workflow
1. Load fingerprint image
2. Image preprocessing:
   - Grayscale conversion
   - Histogram equalization
   - Binarization
   - Thinning
3. Minutiae extraction using Crossing Number algorithm
4. False minutiae filtering
5. Enrollment or Authentication
6. Matching using distance and orientation comparison

---

##  Algorithms & Techniques
- **Crossing Number Algorithm** for minutiae detection
- **Euclidean Distance** for position matching
- **Angular Difference** for orientation comparison
- Threshold-based similarity decision

---

##  User Interface
The MATLAB GUI allows users to:
- Enroll new fingerprints
- Authenticate existing fingerprints
- View real‑time processing steps
- Get instant match results

---

##  How to Run the Project
1. Open MATLAB.
2. Set the current folder to the location of the Application_Files.
3. Run the file "front.m".
4. The graphical user interface (GUI) will appear.
5. Use the GUI buttons to enroll new fingerprints or authenticate existing fingerprints.