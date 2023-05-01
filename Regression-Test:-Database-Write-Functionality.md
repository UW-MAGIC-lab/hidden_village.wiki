## Feature: Database Write Functionality

Author: Jeet Bhakta and Hiruy Gebregiorgis,

Date Added: April 19th, 2023

### Description

The Database Write Functionality feature is located in ExperimentalTask.js and is responsible for recording motion data when the user is participating in a conjecture. It checks for URL parameters to determine if motion data recording is enabled and sets the frames per second (fps) for recording. If the recording parameter is set to true, the feature creates an interval to write motion data to the database at the specified fps.

### Step-by-Step Instruction to Replicate Successful use of the feature aka Happy Path

**Arrange:**

1. Open The Hidden Village game on your device and set the URL parameters for recording to true and fps to a desired value (e.g., https://localhost:1234/?recording=true&fps=30).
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
12. Wait for the game to load the necessary resources.
13. Play through the tutorial.
14. Once you pass the tutorial, the data will begin to record once you start matching the pose motion being displayed.

**Act:**

1. The user performs actions that generate motion data while participating in the conjecture.

**Assert:**

1. Motion data should be written to the database at the specified fps.
2. The interval should continue to write motion data to the database until the component is unmounted.
3. The data being written to Firebase's Real-Time Database sends back **Promise** (/component/firebase/database.js) that we store in array.
4. The Promises are then used to ensure that we do NOT exceed the expected data loss.

### Edge Cases

1. Recording parameter set to false

   - **Edge case:** The recording URL parameter is set to false.
   - **Steps to replicate:**
     - **Arrange:** Open The Hidden Village game on your device and set the URL parameters for recording to false or have no parameters for recording to be false by default (e.g., https://localhost:1234/?recording=false **or** https://localhost:1234/).
     - **Act:** The user performs actions that generate motion data while participating in the conjecture.
     - **Assert:** Motion data should not be recorded or written to the database.

2. FPS parameter not provided

   - **Edge case:** The fps URL parameter is not provided.
   - Steps to replicate:
     - **Arrange:** Open The Hidden Village game on your device with nor URL parameters and it will be 30 fps by default (e.g., https://localhost:1234/).
     - **Act:** The user performs actions that generate motion data while participating in the conjecture.
     - **Assert:** Motion data should be recorded and written to the database at the default fps of 30.

3. Component unmounting
   - **Edge case:** The component is unmounted while recording is in progress.
   - Steps to replicate:
     - **Arrange:** Open The Hidden Village game on your device and set the URL parameters for recording to true and fps to a desired value (e.g., https://localhost:1234/?recording=true&fps=30).
     - **Act:** The user performs actions that generate motion data while participating in the conjecture, and the component is unmounted.
     - **Assert:** The recording interval should stop, and all pending database writes should be completed before the component is fully unmounted to avoid data loss.
