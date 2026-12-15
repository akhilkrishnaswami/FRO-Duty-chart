STAFF ATTENDANCE APP
====================
This is a lightweight Android-friendly Progressive Web App (PWA).

Files:
- index.html: the app
- manifest.webmanifest: install metadata
- sw.js: offline cache

To install on Android:
1. Host these files on an HTTPS website (for example, your own web hosting).
2. Open the website in Chrome on Android.
3. Open Chrome menu (⋮) and choose "Install app" or "Add to Home screen".

The app stores attendance in that browser's local storage on that device. Use Backup regularly.
It is not a signed APK and does not sync between multiple phones.

Excel:
Open Staff_Attendance_Register.xlsx. Change the month start date in Attendance!B3.
Enter staff on the Staff List sheet and use dropdown codes P, R, D, CL, OD in Attendance.
Daily present totals and the individual summary are formula-driven.
