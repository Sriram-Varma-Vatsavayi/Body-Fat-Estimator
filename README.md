# Body Fat Estimator

A computer vision-based body fat estimation system that uses pose detection and instance segmentation to calculate body fat percentage from a single photograph.

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.0%2B-green.svg)](https://opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Latest-orange.svg)](https://mediapipe.dev/)
[![Flask](https://img.shields.io/badge/Flask-2.0%2B-red.svg)](https://flask.palletsprojects.com/)

## Table of Contents
- [Project Description](#project-description)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Dependencies](#dependencies)
- [How It Works](#how-it-works)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Project Description

The Body Fat Estimator is an AI-powered application that estimates body fat percentage using computer vision techniques. By analyzing a single full-body photograph and the person's height, the system calculates various body measurements and correlates them with a trained dataset to provide accurate body fat estimations.

The system combines:
- **MediaPipe** for pose landmark detection
- **PixelLib** for instance segmentation
- **Machine learning** correlation with anthropometric data
- **Flask API** for web service integration

## Features

- 🔍 **Pose Detection**: Uses MediaPipe to identify key body landmarks
- 🎯 **Instance Segmentation**: Employs PixelLib for precise body boundary detection
- 📏 **Automatic Measurements**: Calculates shoulder width, waist circumference, and other metrics
- 🧮 **Body Fat Estimation**: Correlates measurements with trained dataset for accurate predictions
- 🌐 **REST API**: Flask-based web service for easy integration
- 🖼️ **Image Processing**: Handles various image formats and sizes
- ⚡ **Real-time Processing**: Fast estimation results

## Installation

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Required Model Files
Download the required PixelLib model:
```bash
wget https://github.com/ayoolaolafenwa/PixelLib/releases/download/0.2.0/pointrend_resnet50.pkl
```

### Install Dependencies
```bash
pip install mediapipe opencv-python pixellib torch torchvision flask flask-cors pandas numpy
```

### Setup
1. Clone or download this repository
2. Place the `pointrend_resnet50.pkl` model file in the project directory
3. Ensure you have the `DS.csv` dataset file in the project directory

## Usage

### Command Line Interface
```bash
python body_measurments.py [height_in_cm]
```

Example:
```bash
python body_measurments.py 175
```

This will process `InputImage.jpg` and output body measurements and estimated body fat percentage.

### Web API
Start the Flask server:
```bash
python program.py
```

The API will be available at `http://localhost:5000`

#### Making API Requests
```bash
curl -X POST -F "file=@your_image.jpg" -F "height=175" http://localhost:5000/bfestimate
```

#### Python Example
```python
import requests

url = "http://localhost:5000/bfestimate"
files = {'file': open('person_image.jpg', 'rb')}
data = {'height': '175'}

response = requests.post(url, files=files, data=data)
result = response.json()
print(f"Estimated Body Fat: {result['result']}%")
```

## API Reference

### POST /bfestimate

Estimates body fat percentage from an uploaded image.

**Parameters:**
- `file` (multipart/form-data): Image file containing a full-body photograph
- `height` (form field): Person's height in centimeters

**Response:**
```json
{
  "result": "15.24"
}
```

**Error Responses:**
```json
{
  "error": "Please upload the image"
}
```

```json
{
  "error": "Please provide height"
}
```

```json
{
  "error": "Error in processing body fat: [error details]"
}
```

## Dependencies

### Core Libraries
- **OpenCV (cv2)**: Image processing and computer vision
- **MediaPipe**: Pose detection and landmark identification
- **PixelLib**: Instance segmentation for body boundary detection
- **NumPy**: Numerical computations
- **Pandas**: Data manipulation and CSV processing
- **Flask**: Web framework for API
- **Flask-CORS**: Cross-Origin Resource Sharing support

### System Requirements
- Python 3.7+
- Sufficient RAM for image processing (minimum 4GB recommended)
- Camera or image files for input

## How It Works

1. **Image Preprocessing**: Input image is resized to 750x750 pixels for consistent processing

2. **Pose Detection**: MediaPipe identifies 33 pose landmarks on the human body

3. **Instance Segmentation**: PixelLib creates a detailed mask of the person's body boundaries

4. **Measurement Calculation**:
   - Shoulder width (distance between shoulder landmarks)
   - Waist circumference (estimated from hip landmarks and body contour)
   - Arm and leg measurements for validation

5. **Scale Calibration**: Uses the person's known height to convert pixel measurements to real-world dimensions

6. **Body Fat Estimation**: Correlates measurements with the training dataset (`DS.csv`) using a weighted similarity algorithm

7. **Result**: Returns estimated body fat percentage

### Key Landmarks Used
- Points 11, 12: Shoulder landmarks
- Points 23, 24: Hip landmarks  
- Points 15, 16: Wrist landmarks
- Point 28: Ankle landmark

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow PEP 8 style guidelines
- Add docstrings to functions
- Include error handling for edge cases
- Test with various image sizes and poses

## License

This project is available for educational and research purposes. Please ensure you have appropriate licenses for the underlying models (MediaPipe, PixelLib) for commercial use.

## Contact

For questions, suggestions, or issues:
- Create an issue in this repository
- Contact the development team

---

⚠️ **Disclaimer**: This tool provides estimations for informational purposes only. For accurate body composition analysis, consult with healthcare professionals and use clinically validated methods.