# Emotion-Based Song Recommendation System

An interactive Python application that detects user emotions via webcam and recommends suitable music from a local dataset.

## Features
- Real-time face detection and emotion recognition.
- Emotion categories: Happy, Sad, Angry, Neutral, Surprise, etc.
- Seamless music playback powered by recommendation logic.

## Installation
1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   ```
2. Install dependencies:
   ```bash
   pip install opencv-python tensorflow pandas
   ```

## Usage
Run the main GUI application:
```bash
python gui_main.py
```

## Project Structure
- `main.py`: Core logic for emotion detection.
- `gui_main.py`: Graphical User Interface.
- `songs.csv`: Dataset for song recommendations.
- `emotion_model.h5`: Trained CNN model for emotion recognition.
