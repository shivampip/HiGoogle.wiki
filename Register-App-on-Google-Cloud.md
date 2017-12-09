(1) Go to [**this link**](https://developers.google.com/mobile/add?platform=android&cntapi=signin&cnturl=https:%2F%2Fdevelopers.google.com%2Fidentity%2Fsign-in%2Fandroid%2Fsign-in%3Fconfigured%3Dtrue&cntlbl=Continue%20Adding%20Sign-In)

(2) Fill your app name and package name

<img src="Images/21.png" width="60%"></img>

(3) Next it will ask for SHA1 Certificate. For getting SHA1 Certificate for your app, In your Android Studio
Right Side (vertical) 
**Gradle> Project Name> Project Name(root)> Tasks> android> signingReport (double click)**

<img src="Images/22.png" width="50%"></img>

(4) It will generate Signin report. Copy the SHA1 Certificate from it

<img src="Images/23.png" width="60%"></img>

(5) Fill this SHA1 Certificate in the form and click Generate Configuration file

<img src="Images/24.png" width="60%"></img>

(6) Download 'google-services.json' file

<img src="Images/25.png" width="60%"></img>

(7) Paste this file in Android Studio
First Switch to Project View
**Project Name> app> (Paste here)**

<img src="Images/26.png" width="40%"></img>

DONE