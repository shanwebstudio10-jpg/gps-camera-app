GPS Camera – APK உருவாக்கும் வழி (Android Studio தேவையில்லை)

1. இந்த folder-ஐ VS Code-ல் திறக்கவும்.
2. GitHub-ல் புதிய repository உருவாக்கவும் (எ.கா. gps-camera-app).
3. VS Code terminal-ல்:
     git init
     git add .
     git commit -m "gps camera"
     git branch -M main
     git remote add origin https://github.com/<உங்கள்-username>/gps-camera-app.git
     git push -u origin main
4. GitHub repo -> Actions tab -> "Build APK" ஓடும் (சுமார் 5-8 நிமிடம்).
5. முடிந்ததும் அந்த run-ஐ திறந்து கீழே "GPS-Camera-APK" artifact-ஐ download செய்யவும் (zip).
6. Zip-ஐ extract செய்து app-debug.apk-ஐ போனுக்கு அனுப்பி install செய்யவும்
   (Settings-ல் "Install unknown apps" அனுமதிக்கவும்).
7. ஆப் திறந்து Camera + Location அனுமதி கொடுக்கவும்.
