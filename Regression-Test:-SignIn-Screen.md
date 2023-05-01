## Feature: SignInScreen

Author: Christian Stewart and Ethan Stone,

Date Added: Februray 22nd, 2023

### Description

The SignInScreen is a React component that allows users to log in using their email and password. If the user is not logged in when they load the website, they will be redirected to the SignInScreen. When the user inputs their email and password and clicks "Sign In", they will be redirected to the landing page of the application, which shows "Hidden Village" and a big "Start" button. If the user is already logged in when they load the website, they will be sent directly to the landing page.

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

**Act:**

1. The user inputs a valid email address and password.
2. The user clicks the "Sign In" button.

**Assert:**

1. The user should be redirected to the landing page.
2. The landing page should display "Hidden Village" and a big "Start" button.

### Edge Cases

1. Incorrect email or password

   - **Edge case:** The user inputs an incorrect email or password combination.
   - **Steps to replicate:**
     - **Arrange:**
       1. Load The Hidden Village game.
       2. Once the game loads, the user should be redirected to the SignInScreen.
       3. Enter in Username/Password that is provided.
       4. Click "Submit" button.
       5. The error message for entering invalid username/password appears.
     - **Act:** The user inputs an incorrect email or password and clicks the "Sign In" button.
     - **Assert:** The SignInScreen should display an error message indicating that the email or password is incorrect and prompt the user to try again.

2. User is already logged in
   - **Edge case:** The user is already logged in when they load the website.
   - **Steps to replicate:**
     - **Arrange:**
       1. Load The Hidden Village game.
       2. Once the game loads, you will be redirected to the game home page.
     - **Act:** The user loads the website.
     - **Assert:** The user should be redirected to the landing page, which displays "Hidden Village" and a big "Start" button, without having to sign in again.
