# Track EEE

A free CGPA planner for BUET Electrical and Electronic Engineering (EEE) students.

Developed by Prionta (2506066).

Enter your current CGPA, the last term you finished and your target CGPA. Freshers who haven't finished a term yet can choose "None yet: starting L1-T1" and plan from their target alone. Every page then recalculates from your own numbers.

## Features

- The average GPA you need in each remaining term, the highest CGPA still possible, and how many grade points you can give away per term
- A chart of how the window closes if you hold different paces
- How CGPA moves: BUET's grade scale, retakes and the F rule
- Marks-to-grade calculator (attendance, class tests and the final)
- Course map of keystone courses, built from the booklet's "Knowledge required" lines
- Workload by term and where lab marks come from
- Three strategies set from your numbers, plus a recovery plan
- Term rhythm and a weekly checklist with saved ticks
- Term-by-term roadmap, tuned to your goal (research, higher studies or industry)
- CGPA simulator and a term-GPA builder
- Rules with booklet page and BUET rule references
- Dark mode and adjustable text size
- Works as a web app: add it to your phone's home screen and it opens with its own icon

Your numbers, checklist ticks and settings are saved only in your own browser.

## Sources

- OBE Curriculum for the Undergraduate Program, Department of EEE, BUET (February 2023)
- [BUET EEE: Rules and Regulations for Undergraduate Programme under Course System](https://eee.buet.ac.bd/academics/undergraduate/rules/BUET_EEE_UG_2020_RULES_N_REGULATIONS.pdf)

This is not an official BUET document. Check any rule with your adviser before you rely on it.

## Technologies

- HTML5
- CSS3
- JavaScript (one file, no build step)

## Website

Visit: https://track-eee.web.app

Also on GitHub Pages: https://prionta2018-collab.github.io/track_eee/

On an Android phone, open the site in Chrome and choose **Add to Home screen** (or **Install app**). On an iPhone, open it in Safari and choose **Share → Add to Home Screen**. It then opens like an app, with its own icon.

## Publishing on Firebase Hosting

`firebase.json` publishes only the web app (10 files: `index.html`, `404.html`, `manifest.webmanifest`, six icons and the link-preview image), never this README or the `.git` and `.github` folders.

One-time setup:

1. In the [Firebase console](https://console.firebase.google.com/), choose **Create a project** and name it `track-eee`. Google Analytics isn't needed. If Firebase gives the project a different ID, put that ID in `.firebaserc` and `.github/workflows/deploy-firebase.yml`, and in the three `track-eee.web.app` addresses near the top of `index.html`.
2. Install the Firebase CLI (needs Node.js): `npm install -g firebase-tools`, then `firebase login`.
3. In this folder, run `firebase deploy --only hosting`. The site appears at https://track-eee.web.app.

**Publish every update automatically:** connect Firebase to GitHub once. In this folder, run `firebase init hosting:github` and enter `prionta2018-collab/track_eee` as the repository. Answer **No** to the build script, and **No** to automatic deployment when a pull request is merged, because `.github/workflows/deploy-firebase.yml` already does that. The command stores a key called `FIREBASE_SERVICE_ACCOUNT_TRACK_EEE` in the repository's secrets. It also writes a `firebase-hosting-pull-request.yml` file into your local copy, which you can delete. After that, every change to `main` is published to Firebase by itself. Until the key exists, the workflow skips publishing instead of failing.

To publish by hand at any time, run `firebase deploy --only hosting` in this folder.

## License

Currently, no open-source licence has been specified.
