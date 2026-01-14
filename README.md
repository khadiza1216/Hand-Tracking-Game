# Hand-Tracking Game
A real-time interactive game built with Python where players use their index finger to "catch" appearing targets. The project uses the MediaPipe Hands solution to map hand landmarks and OpenCV for the graphical interface.

## 🚀 Features:

Real-time Hand Tracking: Uses MediaPipe's high-fidelity hand landmark detection.

Collision Detection: Detects when the user's index finger tip overlaps with the target coordinates.

Dynamic Scoring: Keeps track of points and regenerates targets at random locations upon a "hit."

Visual Feedback: On-screen score display and landmark drawing.


## 🎮 How to Play
Launch the script: Run the Python file in your terminal.

Calibration: Position yourself in front of your webcam.

The Goal: Use your Index Finger Tip to touch the green circles appearing on the screen.

Scoring: Every time you touch a circle, your score increases, and a new target appears.

Exit: Press the 'q' key on your keyboard to close the game window.

## 📂 Project Structure
main.py: The core script containing hand detection logic, the game loop, and rendering.

README.md: Project documentation.

## 🔍 How it Works
The application follows a simple processing pipeline:

Frame Capture: Captures video frames from the webcam.

Processing: Converts the BGR image to RGB and processes it through mp_hands.

Coordinate Mapping: Converts normalized hand landmark coordinates into pixel coordinates based on the window size.

Logic: Specifically tracks HandLandmark.INDEX_FINGER_TIP. If the Euclidean distance (or coordinate overlap) between the finger tip and the target is within a certain threshold, a "hit" is registered.


---
***Khadiza Bony***  
Software Engineering Student   
Noakhali Science and Technology University
