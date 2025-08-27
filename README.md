# Agriculture Surveillance System

An AI-powered agricultural surveillance system designed for real-time crop health monitoring and weed detection using UAV-captured imagery. The system leverages deep learning and computer vision techniques to deliver efficient and accurate analysis for precision agriculture.

## 🚀 Features
- End-to-end UAV image analysis pipeline for **real-time crop health assessment** and **weed detection**.  
- Built with **YOLOv8m** and **OpenCV** for object detection and visual processing.  
- Integrated **Swin Transformer backbone** into YOLOv8m with a curriculum-style training schedule:
  - **Head-only warm-up → Full fine-tuning**
  - Improved mAP50 from **0.875 → 0.905**  
- Cross-dataset robustness validated on an external weed dataset (**mAP50 = 0.889**).  
- Optimized inference speed to **20 ms/image** for near real-time performance.  

## 🛠 Tech Stack
- **Languages:** Python  
- **Frameworks & Libraries:** PyTorch, Ultralytics YOLO, Swin Transformer, OpenCV  
- **Modeling:** YOLOv8m with Swin Transformer backbone  

## 📊 Results
- Achieved **high detection accuracy (mAP50 = 0.905)** after fine-tuning.  
- Ensured **robustness across datasets** with external validation (mAP50 = 0.889).  
- Delivered **real-time performance** with 20 ms per image inference.  

