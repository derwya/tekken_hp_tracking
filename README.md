[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/VrCjVKFB)

# Tekken 3 Health Bar Estimation - Computer Vision Assignment

## Overview
This notebook implements a classical computer vision pipeline to track and estimate health bars (HP) in Tekken 3 gameplay footage. The solution uses only OpenCV and NumPy, without any neural networks.


---

### Problem Statement
The goal is to automatically detect and track the health bars of both players in Tekken 3 gameplay videos, calculate their HP percentages in real-time, and overlay this information on the video.

### Challenges
- Health bars use specific colors (cyan for remaining HP, red for lost HP)
- Bars change dynamically during gameplay
- Need to distinguish between left and right player
- Must handle edge cases (0% HP, 100% HP)
- Temporal consistency across frames

---


### Core Approach
Our solution uses color-based segmentation in HSV color space to detect health bar components:

1. Identify cyan (remaining HP) and red (lost HP) regions.
2. Extract rectangular regions from detected colors.
3. Combine cyan and red regions to form complete HP bars.
4. Track bars across frames for stability.
5. Compute HP as `(cyan_width / total_width) × 100`.
6. Overlay results on video.


---

### Results

[![Watch the video](https://img.youtube.com/vi/iCgYcnZp-lM/0.jpg)](https://www.youtube.com/watch?v=iCgYcnZp-lM)


---


### Generalizability

The solution is designed to be generalizable across different Tekken 3 videos:

- Uses percentage of frame dimensions rather than fixed pixel values.
- Color bounds in HSV are robust to lighting variations.
- Maintains consistency even when detection temporarily fails.
- Multiple geometric constraints prevent false positives.

### Limitations

- Assumes HP bars are in the top 30% of the frame
- Requires consistent cyan/red color scheme
- May need threshold tuning for very different video qualities

---

## Conclusion

This solution successfully implements a classical pipeline for HP bar tracking in Tekken 3 using only OpenCV and NumPy. The combination of color segmentation, geometric filtering, and temporal tracking provides robust and accurate HP estimation in real-time.