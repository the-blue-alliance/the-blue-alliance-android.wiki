This page is a guide for getting set up to debug the cloud portion of the app with your own servers. 

## The Server

You first need a server running [The Blue Alliance](https://github.com/the-blue-alliance/the-blue-alliance) to test with. If you don't already have one, you can create a new Google App Engine project that you can deploy to.

1. Go to [The Google Developer Console](console.developers.google.com/) and create a new project.
2. Once the project is created, go into the APIs and Auth section and make sure the following APIs are enabled for your project: "Google Cloud Messaging for Android" and "Google+ API"
3. Next, you will have to generate some credentials to use. Under APIs and Auth, go to the "Credentials" section. Here, you will need to generate 2 OAuth client IDs. 
 - The first one is a Client ID for a web application.  Use you app engine's project URL (http://project-name.appspot.com) to fill in redirect URIs (https://project-name.appspot.com/oauth2callback) and Javascript Origins (https://project-name.appspot.com). 
 - The second one is for an Installed Android Application. For the package name, put in the app's development package name ('com.thebluealliance.androidclient.development'). And then [find the SHA1 fingerprint](http://stackoverflow.com/questions/15727912/sha-1-fingerprint-of-keystore-certificate) of your debug key and add it. 
4. Now, go a little further down the page, you will have to generate an API Access key for a Server application. In the allowed IP block, you can put 0.0.0.0/0 to allow requests from anywhere (or add in your server's static IP)
5. Now, you can deploy the TBA Server. From the App Engine SDK, you can run 

        ./appcfg.py --oauth2 update /path/to/tba/code 
6. Now, you can go to the Sitevar page in the admin panel (http://project-id.appspot.com/admin/sitevars) and add the following sitevars:

 | Name | Value |
 | ---- | ----- |
 | android.clientId | The client ID you generated for the Android application in step 3 |
 | appengine.webClientId | The client ID you generated for the web application in step 3 |
 | gcm.serverKey | The API Key you generated in step 4 |
