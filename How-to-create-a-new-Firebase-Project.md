# Detailed step-by-step instruction on how to create a new project

**1. Go to the Firebase Console website (https://console.firebase.google.com/) and sign in with your Google account credentials.**

**2. Click on the "Add Project" button to create a new Firebase project.**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/f6a1e6ce-a550-4817-9e6a-37cf7965115d)

**3. Enter a project name in the field provided.**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/720e1fa4-9a06-46c2-92ce-053a4f647ac4)

**4. Choose a country/region for your project location. This is important because it determines where your data will be stored and processed. Choose the region closest to your users for the best performance.**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/a78361e4-e149-4195-aada-0ccf1f964b89)

**5. Click "Create Project" to create your new Firebase project.**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/170a826b-4b2b-4ea1-87a7-0fef80742688)

**6. Once the project is created, you will be taken to the project overview page. This is where you can manage all aspects of your Firebase project.**

**7. To add Firebase to your app, you need to create a Firebase app. Click on the "Web" icon (</>) to create a new web app.**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/c7f6e470-91bb-4afd-a098-a18de451754a)

**8. Give your app a nickname, which can be any name you want to identify your app.** 

**9. Click "Register App" to generate a Firebase configuration object.**

**10. Enable Firebase services that you want to use in your app. You can enable services by clicking on the corresponding service from the Firebase console dashboard in the "Build" tab.**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/079e5d81-cb55-4a1d-bbc2-a1aecaf27593)

**11. When setting up Realtime Database (in the "Build" tab), Click "Create Database.**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/2f4b42b7-3412-4b42-b30b-4a17430c9f4b)

**12. Select the correct server under the dropdown and click "Next" once you pick a server.** 

**13. Next, set rules to "Start in Locked Mode" (to ensure that there is no one from outside who is able to access the project's data) and Click "Enable".**

**14. Now you have created the database, and the data that is sent to database can be found in "Realtime Database" under "Build" tab.**

**15. When setting up Firebase Authentication (in the "Build" tab), Click "Get Started".**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/070215fa-0acf-4ec3-956c-5dd16321c9df)

**16. Select a login method, then highlight the option to be on and cick "Save".**

**17. To add more methods, Click "Add new provider".**

**18. Now you have set up authentication, and the user list  can be found in "Authentication" under "Build" tab.**

**19. You will be given a configuration object that contains a unique set of keys that identify your Firebase app. This object needs to be added to your app's source code to enable Firebase services.**

**20. On the sidebar to the left, click gear icon next to "Project Overview".**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/bdf989b5-efef-4d0b-a6a6-1b2f0d6d7bc6)

**21. Then Click "Project Setting".**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/7153ec1a-7f21-43f7-87ca-a23fcdf20fac)

**22. Copy the configuration object to your clipboard because this will be the secret key which connects the webapp with Firebase.**
![image](https://github.com/UW-MAGIC-lab/hidden_village/assets/112580620/bcda9e76-554f-4fd8-aa99-1cc9c4fd57aa)

**23. Now, Firebase is set up!!**
