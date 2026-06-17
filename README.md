# Face Recognition App (Python / Flask)

A web application that uses a machine learning model to detect faces in uploaded images and classify the gender of the person with a confidence percentage.

## Features

* Upload an image (.jpg, .jpeg, .png)
* Detects and draws a bounding box around the face
* Classifies gender as Male or Female
* Returns a confidence percentage for each prediction
* Built with Flask and integrated with a machine learning model
* Deployed with Gunicorn

## Project Structure

```
main.py            # Application entry point
views.py           # Route handlers and ML model logic
templates/
    index.html     # Home page
    response.html  # Results page
static/            # CSS, images, and assets
requirements.txt   # Python dependencies
Procfile           # Gunicorn deployment config
Aptfile            # System-level dependencies
README.md          # This file
```

## Installation

1. Clone the repository:
git clone git@github.com:anyayameen30-art/Face-Recognition-App.git
cd Face-Recognition-App

2. Create and activate a virtual environment:
python -m venv .venv
source .venv/bin/activate

3. Install dependencies:
pip install -r requirements.txt

## Usage

1. Run the app:
python main.py

2. Open your browser and go to:
http://127.0.0.1:5004

3. Click App in the navigation bar
4. Click Choose File and select an image
5. Click Upload & Predict

## Output Example

Gender detected: Male — Confidence: 100%
Gender detected: Female — Confidence: 75%

## Notes

* Supported image formats: .jpg, .jpeg, .png
* The model works best with clear, front-facing photos
* Confidence percentage indicates how certain the model is about the prediction

## License

This project is for educational purposes as part of the Diploma in Artificial Intelligence Advancement.
