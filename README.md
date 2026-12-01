# StudySphere — Firestore Lab Assignment 2

## Start
Extract the ZIP into a new folder named StudySphere. Open that folder in VS Code (package.json and index.html should be directly inside). Run `npm install` then `npm run dev`. The initial demo is browser storage only, not assignment evidence.

## Cloud setup
Create a separate Firebase project, register a web app and copy only its configuration object into firebase-config.js, keeping `export const firebaseConfig`. Create a Standard default Firestore database in production mode. Enable Google sign-in in Authentication, select a support email, and add localhost to authorized domains if absent. Sign in on StudySphere. Initial read permission errors are expected until rules are published. In Firebase Authentication > Users copy your UID. In Firestore > Rules paste firestore.rules with REPLACE_WITH_YOUR_UID replaced by that UID and Publish. Refresh the site. This single-owner lab design keeps the exact top-level students and courses collections required by the assignment. Use fictional records only. Do not use these rules for a multi-user production portal.

## Evidence steps
1. Courses > Load sample records once (four auto-ID documents). Screenshot console Data and website.
2. Show all courses; screenshot document IDs and all fields.
3. Edit one instructor, save; edit another course's credit hours, save. Verify both in console and screenshot.
4. Delete one course; screenshot success and remaining records.
5. Students > Load sample records once. Click Semester > 5, CGPA >= 3.5, SE students, CGPA < 3.0 separately and capture each.
6. Click Top 3. Expected Ayesha 3.90, Sara 3.85, Ali 3.65 (on untouched sample data).
7. Click High-performing CS. If an index error occurs, click the Firebase link to create the composite index. Retry when enabled. Expected Ayesha and Ali on untouched sample data.
8. Open the app in two tabs signed in to the same account. Start listener in tab 2; add a fictional student and edit that student in tab 1. Capture live results in tab 2, then Stop listener.
Submit app.js and genuine screenshots. Sample course codes and instructor names are illustrative. The checklist is manual and local to the browser. Authentication, writes and index creation need live testing on your computer.
