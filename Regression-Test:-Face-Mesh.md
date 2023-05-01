## Feature: Face Mesh Drawing

Author: Jeet Bhakta and Christian Stewart,

Date Added: March 22nd, 2023

### Description

The Face Mesh Drawing feature is responsible for drawing a face mesh of the 468 face landmarks provided by MediaPipe. It draws tiny dots on the canvas for each of the landmarks, creating a visual representation of the face mesh on the screen. It uses the fillColor variable for the dots' fill color and the strokeColor variable for the dots' stroke color.

### Step-by-Step Instruction to Replicate Successful use of the feature aka Happy Path

**Arrange:**

1. Open The Hidden Village game on your device.
2. Wait for the game to load.
3. Once the game is loaded, the SignInScreen should appear automatically.
4. Type in the username and password that you have been provided with in the appropriate fields.
5. Double-check the username and password to ensure that they are accurate and free of typos or mistakes.
6. Click on the "Submit" button to proceed.
7. Wait for a few seconds for the system to verify your account details and log you in.
8. Once you have been authenticated, you will be redirected to the game's home page.
9. From here, you can start playing The Hidden Village game.
10. On the game's home page, locate the big "Start" button.
11. Use your mouse or touchpad to click on the "Start" button.
12. Wait for the game to load the necessary resources and initialize the face tracking technology.
13. After the game has finished loading, you should see a live video feed of yourself on the screen.
14. The system will overlay a face mesh onto your video feed, which will help to track your facial expressions and movements.
15. You can now move your face and make different expressions to control your character's movements in the game.
16. As you play the game, the face mesh will update in real-time, allowing you to see how your movements.

**Act:**

1. The face mesh drawing function is called, iterating through the face landmarks in poseData.
2. For each face landmark, the function checks whether the landmark's x or y coordinate is larger than the width or height, and if not, it draws a circle at the corresponding position.

**Assert:**

1. A face mesh should be drawn on the screen or canvas using the provided face landmarks data.
2. The face mesh should be drawn with the specified fill and stroke colors.
3. No face landmark circle should be drawn outside the bounds of the screen or canvas.

### Edge Cases

1. Invalid or missing face landmarks data

   - **Edge case:** The poseData object contains invalid or missing face landmarks data.
   - **Steps to replicate:**
     - **Arrange:** Pass an invalid or empty poseData object provided by MediaPipe to the face mesh drawing function.
     - **Act:** The face mesh drawing function is called.
     - **Assert:** No face mesh should be drawn.

2. Invalid width or height values

   - **Edge case:** The width or height variables have invalid or undefined values.
   - **Steps to replicate:**
     - **Arrange:** Pass invalid width or height values to the face mesh drawing function.
     - **Act:** The face mesh drawing function is called.
     - **Assert:** The function should handle the invalid input and not cause the application to crash. No face mesh should be drawn.

3. Invalid or undefined fill or stroke colors
   - **Edge case:** The fillColor or strokeColor variables have invalid or undefined values.
   - **Steps to replicate:**
     - **Arrange:** Pass invalid or undefined fill or stroke color values to the face mesh drawing function.
     - **Act:** The face mesh drawing function is called.
     - **Assert:** The function should handle the invalid input and use default colors or not draw any face mesh. The application should not crash.
