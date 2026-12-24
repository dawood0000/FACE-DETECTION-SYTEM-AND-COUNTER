# FACE-DETECTION-SYTEM-AND-COUNTER
  IT IS BASED ON FACE DETECTION WITH PERSON ENTRIES . THERE IS DASHBOARD AND BUTTTONS GIVE FOR LIMIT CONTROL OVER MODEL
# Face Detection & People Counter

Detects faces in a webcam feed or video, draws a box around each one, shows the live people count and saves it with a timestamp to a CSV file. It detects faces only and does not identify anyone.

## Tools
Python, OpenCV (Haar cascade), NumPy

## Setup (Windows)
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt

## Run
Webcam:

    python main.py

Video file:

    python main.py --video test_videos/one_person.mp4

Press Q to quit and S to save a screenshot. Counts are saved in output/counts.csv.

## How It Works
1. Reads each frame.
2. Converts it to grayscale and improves contrast.
3. Detects faces with a Haar cascade.
4. Draws boxes and shows the count.
5. Saves the count to CSV once per second.

## Test Data
Three videos: one person, several people, and low light or far faces.
Source: [write "Recorded by me with permission" or the video link]

## Limitations
Side faces, covered faces, small faces and low light may be missed. Some patterns may be wrongly detected as faces.
