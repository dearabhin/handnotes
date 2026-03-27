Because of how macOS handles camera privacy permissions and the architecture differences of Apple Silicon (M1/M2/M3 chips), running MediaPipe directly inside TouchDesigner's built-in Python environment is notoriously unstable and will likely crash the software. 

The industry standard, and by far the most reliable method on a Mac, is the **decoupled OSC architecture**. You will run a standalone Python script in your Mac's terminal that handles the heavy AI processing, and it will instantly beam the lightweight coordinate data into TouchDesigner over a local network connection.

Here is your step-by-step guide to setting this up on macOS.

### 1. Set Up Your Mac Python Environment
You need to install the required libraries on your Mac's system Python, not TouchDesigner's Python.

1. Open your Mac's **Terminal** app.
2. It is highly recommended to have the latest version of Python installed (you can download it from python.org or use Homebrew: `brew install python`).
3. Install the three necessary libraries by pasting this command into your terminal and pressing Return:
   `pip3 install mediapipe opencv-python python-osc`
   *(Note: `python-osc` is the library that will allow Python to talk to TouchDesigner).*

### 2. The Python Tracker Script
Create a new folder on your Mac desktop called "HandTracker". Inside that folder, create a new text file and name it `tracker.py`. 

Paste the following code into `tracker.py` and save it. This script accesses your Mac's webcam, processes the hand tracking, and sends the coordinates to a specific network port (Port 7000).

```python
import cv2
import mediapipe as mp
from pythonosc import udp_client

# 1. Setup OSC Client
# This tells Python to send data to your local machine on Port 7000
osc_client = udp_client.SimpleUDPClient("127.0.0.1", 7000)

# 2. Initialize MediaPipe
mp_hands = mp.solutions.hands
hands = mp_hands.Hands(
    max_num_hands=1, 
    min_detection_confidence=0.7,
    min_tracking_confidence=0.7
)

# 3. Open Mac Webcam (0 is usually the built-in FaceTime camera)
cap = cv2.VideoCapture(0)

print("Starting camera... Press ESC in the video window to quit.")

while cap.isOpened():
    success, image = cap.read()
    if not success:
        continue

    # Flip the image horizontally for a natural mirror effect
    image = cv2.flip(image, 1)
    
    # MediaPipe requires RGB color space, OpenCV uses BGR
    image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
    
    # Run the ML model
    results = hands.process(image_rgb)

    if results.multi_hand_landmarks:
        for hand_landmarks in results.multi_hand_landmarks:
            # Grab wrist coordinates
            wrist_x = hand_landmarks.landmark[mp_hands.HandLandmark.WRIST].x
            
            # Flip Y axis so it matches TouchDesigner's bottom-up coordinate space
            wrist_y = 1.0 - hand_landmarks.landmark[mp_hands.HandLandmark.WRIST].y
            
            # Send the data to TouchDesigner!
            osc_client.send_message("/wrist/x", wrist_x)
            osc_client.send_message("/wrist/y", wrist_y)
            
            # Draw visual debug lines on the camera feed
            mp.solutions.drawing_utils.draw_landmarks(
                image, hand_landmarks, mp_hands.HAND_CONNECTIONS)

    # Show the camera feed window
    cv2.imshow('Mac MediaPipe Tracker', image)
    
    # Press ESC to exit the loop
    if cv2.waitKey(5) & 0xFF == 27:
        break

cap.release()
cv2.destroyAllWindows()
```

### 3. Run the Tracker
1. Go back to your Terminal.
2. Navigate to the folder where you saved the script. You can do this by typing `cd ` (with a space after it) and dragging the "HandTracker" folder from your desktop directly into the terminal window, then pressing Return.
3. Run the script by typing: `python3 tracker.py`
4. A window will pop up showing your webcam feed with skeletal tracking on your hand. **Keep this window open and running in the background.** *(Note: macOS might ask for permission for Terminal/Python to access your camera. Click "Allow").*

### 4. Receive the Data in TouchDesigner
Now that your Python script is broadcasting the coordinates, you just need to catch them in TouchDesigner.

1. Open TouchDesigner on your Mac.
2. Double-click anywhere on the blank network editor to open the OP Create Dialog.
3. Go to the **CHOP** tab (green).
4. Select **OSC In** and place it in your network.
5. Click on the `osc1` node you just created. Look at its parameter window in the top right.
6. Find the **Network Port** parameter and change it from `10000` to `7000`.

Instantly, you should see two channels appear inside the `osc1` node: `wrist/x` and `wrist/y`. As you move your hand in front of the camera, those numbers will update in real-time at a buttery smooth 60 frames per second, while your Python script handles all the heavy lifting in the background.