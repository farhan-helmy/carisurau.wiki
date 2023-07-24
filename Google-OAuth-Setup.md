## Overview

We are using Google OAuth to allow user to sign in into the application, and make adjustment to the records. If you are developing or contributing to this project, kindly follow the steps to configure your local OAuth.

## Pre-Requisites

You will need to register to Google Cloud, in order to create project.

https://console.cloud.google.com/

Click "Select a Project", and setup a new project.

<img width="163" alt="image" src="https://github.com/farhan-helmy/ratemysurau/assets/14009259/8e25d521-76c3-497e-8f52-e1490e7d34a2">

<br/>
<img width="300" alt="image" src="https://github.com/farhan-helmy/ratemysurau/assets/14009259/7fa25325-3d50-4e62-9aed-0bbdd0018dd8">

It'll take some time to setup, so be patient.

## 1. Configuring OAuth Consent Screen

Head over to this link to setup: https://console.cloud.google.com/apis/credentials/consent

Fill in the form as follows:

1. **User Type**: `External`
2. **App Information**
  a. **App Name**: `CariSurau-Dev`
  b. **User Support Email**: `<your email>`
  c. **Developer contact information**: `<your_email>`
3. **Scopes**: Just Save and Continue, no change
4. **Test users**
  a. Click `Add Users`
  b. Fill in your `<email>`
  c. Click "Add" first time
  d. Click "Add" again for second time
  e. Click "Save and Continue"
5. Finally, click **"Back to Dashboard"**

## 2. Configuring Credentials

Head over to this link: https://console.cloud.google.com/apis/credentials

1. Click `+ Create Credentials`, choose `OAuth Client ID`
2. Fill in the forms
  a. **Application Type**: `Web Application`
  b. **Name**: `CariSurau-Dev`
  c. **Authorized Javascript URL**: `http://localhost:3000`
  d. **Authorized redirect URL**: `http://localhost:3000/api/auth/callback/google`
3. Finally, click **"Create"**

For more info about the callback URL, we are using NextAuth Google. More info: https://next-auth.js.org/providers/google
 
You should see a popup with credentials. Those are important secrets and never share with anyone. Do not commit into Git as well.

With that in mind, copy it accordingly into your ENVs.

`/.env`
```
GOOGLE_CLIENT_ID=<Client ID>
GOOGLE_CLIENT_SECRET=<Client secret>
```

## 3. Final Test

To verify that everything works well, feel free to head over to the system and try to login.

<img width="400" alt="image" src="https://github.com/farhan-helmy/ratemysurau/assets/14009259/e0462d6d-5b0e-447b-844d-3f5d6a9e870e">
<br/>

Login using your account as usual.

<img width="400" alt="image" src="https://github.com/farhan-helmy/ratemysurau/assets/14009259/731a557f-aaa6-4545-920c-465050550961">

Finally, you can now add records into the system and play around!

<img width="400" alt="image" src="https://github.com/farhan-helmy/ratemysurau/assets/14009259/a8e51795-2799-458f-be4f-df868b4d54e3">