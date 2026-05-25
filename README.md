# OpenCV Erosion and Dilation

This project demonstrates morphological image processing techniques using Python and OpenCV. Erosion and dilation are fundamental operations used for noise removal, shape enhancement, object extraction, and preprocessing in computer vision applications.

---

## Features

- Load and display an input image
- Convert image to grayscale
- Apply Binary Thresholding
- Perform Erosion Operation
- Perform Dilation Operation
- Compare original and processed outputs
- Visualize morphological transformations using Matplotlib

---

## Technologies Used

- Python 3.7+
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Jupyter Notebook / VS Code

---

## Morphological Operations

### Erosion
Erosion removes small white noises and shrinks foreground objects in a binary image.

### Dilation
Dilation expands foreground regions, fills gaps, and enhances object boundaries.

### Structuring Element (Kernel)
A kernel matrix is used to determine how neighboring pixels affect the morphological operation.

---

## Algorithm

1. Import required libraries
2. Read the input image using OpenCV
3. Convert the image to grayscale
4. Apply Binary Thresholding
5. Create a structuring element (kernel)
6. Perform erosion using OpenCV
7. Perform dilation using OpenCV
8. Display processed outputs using Matplotlib
9. Compare morphological operation results

---



## Applications

- Image Preprocessing
- Noise Removal
- Shape Analysis
- Object Detection
- Medical Imaging
- Computer Vision Systems

---
---

## Result

The implementation successfully demonstrates erosion and dilation operations using OpenCV. These morphological techniques help improve image quality, remove unwanted noise, and enhance object structures for computer vision tasks.

---


## License

This project is open-source and available under the MIT License.
