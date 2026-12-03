## Implementation of Erosion and Dilation Using OpenCV
## Aim
To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

## The program performs the following operations:

Image Erosion
Image Dilation
Software Used
Anaconda – Python 3.7
Jupyter Notebook / VS Code
OpenCV (cv2)
NumPy
Matplotlib

## Algorithm
Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2:
Create a blank image using NumPy.

Step 3:
Insert text onto the image using OpenCV's text drawing function.

Step 4:
Display the original image.

Step 5:
Create a structuring element (kernel) of suitable size.

Step 6: Image Erosion
Apply the erosion operation using the created kernel.
Remove pixels from the boundaries of foreground objects.
Display the eroded image.

Step 7: Image Dilation
Apply the dilation operation using the same kernel.
Add pixels to the boundaries of foreground objects.
Display the dilated image.

Step 8:
Compare the original, eroded, and dilated images.

## Program
Developed By,
Name: Kruthika R
Register No: 212225240075

## Import libraries
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

## Load the coffee image
```
img = cv2.imread("coffee.jpg")

if img is None:
    print("Image not found!")
else:
    print("Image loaded successfully!")
```

## Display the original image
```
plt.figure(figsize=(6, 4))

plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Coffee Image")
plt.axis("off")

plt.show()
```

## Convert into grayscale
```
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

plt.imshow(gray, cmap='gray')
plt.title("Grayscale Image")
plt.axis("off")

plt.show()
```

## Convert into binary image
```
_, binary = cv2.threshold(
    gray, 127, 255, cv2.THRESH_BINARY_INV
)

plt.imshow(binary, cmap='gray')
plt.title("Binary Image")
plt.axis("off")

plt.show()
```
## Create a structuring element (Kernel)
```
kernel = np.ones((5, 5), np.uint8)

print(kernel)
```

## Perform Erosion
```
erosion = cv2.erode(binary, kernel, iterations=1)

plt.imshow(erosion, cmap='gray')
plt.title("Erosion")
plt.axis("off")

plt.show()
```
## Perform Dilation
```
dilation = cv2.dilate(binary, kernel, iterations=1)

plt.imshow(dilation, cmap='gray')
plt.title("Dilation")
plt.axis("off")

plt.show()
```
## Compare all three images
```
plt.figure(figsize=(15, 5))

plt.subplot(1, 3, 1)
plt.imshow(binary, cmap='gray')
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(erosion, cmap='gray')
plt.title("Erosion")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(dilation, cmap='gray')
plt.title("Dilation")
plt.axis("off")

plt.tight_layout()
plt.show()
```
## Output
## orginal image
<img width="728" height="530" alt="image" src="https://github.com/user-attachments/assets/b0d1e831-f1cd-4214-8c23-0c32ec530813" />

## Grayscale image
<img width="782" height="567" alt="image" src="https://github.com/user-attachments/assets/e9e32ed6-6e96-40bd-80b8-706ee93c36ba" />

## Binary image
<img width="708" height="577" alt="image" src="https://github.com/user-attachments/assets/406b3649-a211-4abb-8c1f-a8d83cd3ba21" />

## Erosion image
<img width="753" height="557" alt="image" src="https://github.com/user-attachments/assets/dcf6a0c7-ab38-4397-83bf-79a3d3398215" />

## Dilation image
<img width="702" height="571" alt="image" src="https://github.com/user-attachments/assets/8539495c-c42a-4f74-b3d0-5513c4b6eb1a" />

## Comparision

<img width="1493" height="428" alt="image" src="https://github.com/user-attachments/assets/0b77118f-34c4-44e7-a23b-d55bd6bf315b" />

## Result
Thus, the morphological operations Erosion and Dilation are successfully implemented using OpenCV.

