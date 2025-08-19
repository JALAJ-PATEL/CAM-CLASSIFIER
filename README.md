# Camera Classifier

A simple desktop application for real-time image classification using your webcam. Built with Tkinter, OpenCV, Pillow, and scikit-learn, this project lets you collect images, train a classifier, and predict objects live.

## Features
- Capture images for two custom classes using your webcam
- Train a machine learning model (SVM) on your collected images
- Real-time prediction and auto-prediction mode
- Simple GUI built with Tkinter

## Requirements
- Python 3.8+
- Webcam
- All dependencies listed in `requirements.txt`

## Installation
1. Clone this repository or copy the project files to your machine.
2. (Recommended) Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```

## Usage
1. Run the application:
   ```powershell
   python main.py
   ```
2. Enter names for your two classes when prompted.
3. Use the GUI buttons to capture images for each class.
4. Once you have enough images, click "Train Model".
5. Use "Predict" or enable "Auto Prediction" to classify live images.

## File Structure
- `main.py` - Entry point for the application
- `app.py` - Main GUI and application logic
- `camera.py` - Webcam interface
- `model.py` - Machine learning model logic
- `requirements.txt` - Python dependencies

## Troubleshooting
- **ConvergenceWarning**: If you see a warning about SVM not converging, try capturing more images or increasing `max_iter` in `model.py`.
- **NotFittedError**: Make sure to train the model before using prediction features.
- **ANTIALIAS Error**: Pillow >=10.0.0 uses `PIL.Image.LANCZOS` instead of `ANTIALIAS`.

