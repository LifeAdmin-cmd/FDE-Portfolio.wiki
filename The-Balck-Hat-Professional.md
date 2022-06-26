For this challenge I decided to implement a 2-factor authentication, which you can find [here](https://github.com/LifeAdmin-cmd/FDE-Portfolio/tree/feature/google_auth) at the google_auth branch. With the Google Authentication it is possible to create One-Time Passwords (OTPs) which are required to log into the app. These passwords are recreated every 30 seconds (time based OTP / TOTP) and therefore almost unhackable as long as there is no access by a hacker to the device hosting the Authentication app. However since it's 2.factor authentication even if the OTP is captured by a hacker, the actual password is still required. The probably safest way of 2-factor authentication would be a password and a hardware key, but since I don't have one *yet* I couldn't test a implementation.

Installation:
For the installation firstly I installed the auth views from bootstrap by it's composer package. Afterwards the Google Authenticator package from pragmarx which gives us the ability to make new key pairs with the Google auth servers and and the bacon-qr-code package from Bacon giving us the ability to create new QR codes. After publishing the config file we overwrite the register method with our own, which is creating a new auth key and a qr code which are both passed with a redirect to the authentication blade. This blade contains the key as clear text and the QR code to alternatively scan. 
![Authenticaton page](https://i.ibb.co/M8N0GMg/Screenshot-20220626-025945.png)

Now the migrations have to be updated to include the google auth key in them. 
![Migration](https://i.ibb.co/prtwWK5/Screenshot-20220626-030336.png)



To implement the feature I followed the following tutorial: https://dev.to/roxie/how-to-add-google-s-two-factor-authentication-to-a-laravel-8-application-4jjp