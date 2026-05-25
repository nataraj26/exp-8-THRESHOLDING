# THRESHOLDING
## Aim
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV

## Algorithm
# Step1:
Load the necessary packages

# Step2:
Read the Image and convert to grayscale

# Step3:
Use Global thresholding to segment the image.

# Step4:
Use Adaptive thresholding to segment the image.

# Step5:
Use Otsu's method to segment the image and display the results.
## Program
### NATARAJ KUMARAN S
### 212223230137

```python
# Load the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt




# Read the Image and convert to grayscale

# Step 2: Read the image and convert to grayscale
image = cv2.imread('kishore.tif')  # Replace with your image file path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscale


# Use Global thresholding to segment the image
# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert from BGR to RGB for display
plt.title("Original Image")
plt.axis('off')



# Use Adaptive thresholding to segment the image


# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
# Step 4: Use Adaptive Thresholding to segment the image
# Apply adaptive thresholding using Gaussian method
adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)
global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)

# Use Otsu's method to segment the image 

# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)


# Display the results





```
## Output

![alt text](image.png)

### Global Thresholding

![alt text](image-1.png)

### Adaptive Thresholding

![alt text](image-2.png)

### Optimum Global Thesholding using Otsu's Method

![alt text](image-3.png)

## Result
Thus the images are segmented using global thresholding, adaptive thresholding and optimum global thresholding using python and OpenCV.
