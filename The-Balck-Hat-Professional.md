A live demo can be found [here](https://stormy-stream-58155.herokuapp.com/)!

For this challenge I decided to implement a 2-factor TOTP authentication, which you can find implemented in this project and this google_auth branch [here](https://github.com/LifeAdmin-cmd/FDE-Portfolio/tree/feature/google_auth). With the Google Authenticator it is possible to create One-Time Passwords (OTPs) which are required to log into the app. These passwords are recreated every 30 seconds (time based OTP / TOTP) and therefore almost unhackable as long as there is no access by a hacker to the device hosting the Authentication app. However since it's 2.factor authentication even if the OTP is captured by a hacker, the actual password is still required. The probably safest way of 2-factor authentication would be a password and a hardware key, but since I don't have one *yet* I couldn't test a implementation.

Installation:
For the installation firstly I installed the auth views from bootstrap by it's composer package. Afterwards the Google Authenticator package from pragmarx which gives us the ability to make new key pairs with the Google auth servers and and the bacon-qr-code package from Bacon giving us the ability to create new QR codes. After publishing the config file we overwrite the register method with our own, which is creating a new auth key and a qr code which are both passed with a redirect to the authentication blade. This blade contains the key as clear text and the QR code to alternatively scan. 
![Authenticaton page](https://i.ibb.co/M8N0GMg/Screenshot-20220626-025945.png)

Now the migrations have to be updated to include the google auth key in them. 
![Migration](https://i.ibb.co/prtwWK5/Screenshot-20220626-030336.png)


After adding the key as a fillable to the modal and redefine the create method we set a new route group with the middleware "f2a" provided by pragmarx package added to the Kernels routeMiddleware and create a get route inside of it pointing to the custom register function in the RegisterController. After that we just create a index page for the 2FA in which the OTP is inputted and creating a route for it. Now the feature is basically implemented and can be tested:

1. Register:
![Register](https://i.ibb.co/dbQHc5r/Screenshot-20220626-031504.png)

2. Register the Authenticator App with the created key
![Auth Key](https://i.ibb.co/vvfVWtf/Screenshot-20220626-031649.png)

3. Input your TOTP into the field and your're logged in
![Input TOTP](https://i.ibb.co/JrfSQ2b/Screenshot-20220626-032158.png)
![You're logged in!](https://i.ibb.co/xXPspq6/Screenshot-20220626-032308.png)


To implement the feature I followed the this guide: https://dev.to/roxie/how-to-add-google-s-two-factor-authentication-to-a-laravel-8-application-4jjp