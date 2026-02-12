# Lab-5

## Aim

The aim of this lab is to apply distance-based learning concepts and clustering techniques to computer vision problems. The lab focuses on detecting faces of Plaksha faculty members from an image. Then extracting colour-based features and performing clustering using the K-Means algorithm. And then finally, classifying a template image based on learned clusters.


## Methodology

### **1. Image Acquisition and Preprocessing**
The input image was read using OpenCV and then converted from BGR to grayscale for face detection.

### **2. Face Detection**
The faces were detected using the Haar Cascade Classifier within the grayscale image.

### **3. Feature Extraction**
The detected face boxes were then converted to HSV colour space. After that, the mean Hue and Saturation values were computed to represent each face numerically.

### **4. Clustering using K-Means**
The extracted Hue–Saturation feature vectors were grouped into two clusters using the K-Means algorithm.

### **5. Centroid Computation**
Cluster centroids were calculated to represent the centre of each cluster.

### **6. Template Classification**
A template image was processed similarly and then its clustering was predicted using the trained K-Means model.

### **7. Visualisation**
Scatter plots and face boxes were used to analyse clustering behaviour and classification results.


## Key Findings

- Faces can be represented using simple colour-based features.
- Hue and Saturation provided meaningful separation between face regions.
- K-Means successfully grouped faces based on similarity in feature space.
- Template image Classification was successfully predicted.


## Conclusion

This lab demonstrated how distance-based learning and clustering techniques can be applied to computer vision problems. Basic features such as Hue and Saturation showed meaningful grouping and from them, even classification can be achieved. This highlights the importance of feature selection and visual interpretation in unsupervised learning.


## Visual Results

<img width="1470" height="956" alt="Screenshot 2026-02-12 at 8 54 56 PM" src="https://github.com/user-attachments/assets/d836b2af-558b-4990-bfb7-067845f4f5fd" />

<img width="1024" height="559" alt="Screenshot 2026-02-12 at 9 42 36 PM" src="https://github.com/user-attachments/assets/18125520-c9ef-4f21-a23f-55b7e7bbf631" />

<img width="1023" height="557" alt="Screenshot 2026-02-12 at 9 42 54 PM" src="https://github.com/user-attachments/assets/ce40c26d-dd21-4a85-9183-02363b843556" />

<img width="1470" height="956" alt="Screenshot 2026-02-12 at 8 42 02 PM" src="https://github.com/user-attachments/assets/390cae9e-c40c-4f75-9e5c-0393d9efd540" />

<img width="1027" height="556" alt="Screenshot 2026-02-12 at 9 43 09 PM" src="https://github.com/user-attachments/assets/264439f8-c8c2-479c-acf5-21d1f9732152" />

<img width="1025" height="567" alt="Screenshot 2026-02-12 at 9 43 23 PM" src="https://github.com/user-attachments/assets/8340a807-de5c-46be-be7b-ba7b555b44ed" />
