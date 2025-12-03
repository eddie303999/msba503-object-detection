# msba503-object-detection
(Comparison of YOLOv8 vs Faster R-CNN for vehicle detection)

Overview:
This project compares YOLOv8 and Faster R-CNN on a set of vehicle images. Both models are evaluated based on the number of detected objects, confidence scores, and inference time. An additional brightness metric is extracted for each image.

Models Used
- YOLOv8s (Ultralytics)
- Faster R-CNN ResNet50 FPN (Torchvision)

How to Run:

Install dependencies:

pip install ultralytics torch torchvision pandas pillow opencv-python


Place your images in a folder named images.
Run:

Computer Vision.ipynb

Outputs:
- comparison_table_detailed.csv — detection results
- brightness_table.csv — brightness values

Notes:
The Word document submitted for the script contains the full summary tables and written analysis.
