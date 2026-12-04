# Coin Detection Using OpenCV in Python

## Aim
To detect and count coins in an image using preprocessing, Gaussian blurring, Canny edge detection, and contour extraction techniques in OpenCV.

## Software Used
- Anaconda
- Jupyter Notebook
- Python Libraries: `opencv-python` (`cv2`), `numpy`, `matplotlib`, `os`

## Algorithm
```text
Start
  ↓
Import required libraries (cv2, numpy, matplotlib, os)
  ↓
Load the input image and convert it to Grayscale
  ↓
Apply Gaussian Blur to reduce image noise
  ↓
Apply Canny Edge Detection to extract object boundaries
  ↓
Find external contours using cv2.findContours()
  ↓
Filter contours by area and minimum enclosing circle radius
  ↓
Draw bounding circles, label coin count, and display results
  ↓
Stop
```

## Program

### Step 1: Import Libraries
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os
```

### Step 2: Specify Image Path
```python
image_path = "coin image.jpg"
```

### Step 3: Load Image
```python
# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")
```

### Step 4: Convert to Grayscale
```python
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

### Step 5: Apply Gaussian Blur and Canny Edge Detection
```python
blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)
```

### Step 6: Find External Contours
```python
contours, _ = cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
```

### Step 7: Filter Contours, Draw Enclosing Circles, and Count Coins
```python
output = image.copy()

coin_count = 0
for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Draw contour
    ((x, y), radius) = cv2.minEnclosingCircle(contour)
    if radius > 15:
        coin_count += 1
        cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 2)
        cv2.putText(output, f"{coin_count}", (int(x - 10), int(y + 10)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

print(f"Total coins detected: {coin_count}")
```

### Step 8: Display Original vs. Detected Coins
```python
plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.show()
```

<img width="826" height="378" alt="image" src="https://github.com/user-attachments/assets/824b96b0-65b7-4aef-bd51-65a636ba41c7" />


### Step 9: Display All Intermediate Processing Stages
```python
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```

## Output

<img width="1371" height="325" alt="image" src="https://github.com/user-attachments/assets/bc9cec80-490a-471a-9be8-a0a3dbaf8307" />



## Result
Thus, the coin detection program was successfully implemented using OpenCV in Python, and the coins in the input image were accurately detected, encircled, and counted.
