# Build and download the APK with GitHub Actions

The included `.github/workflows/build-apk.yml` builds a debug APK whenever code is pushed to `main` or `master` (and for pull requests targeting those branches). You can also start it manually from GitHub Actions. Each successful run uploads an artifact named `whatsapp-contact-saver-debug-apk` for 14 days.

## 1. Create a GitHub repository

1. Sign in at [github.com](https://github.com) and create a new repository. Choose a repository name such as `whatsapp-contact-saver`. Public or private is your choice; private is appropriate if you do not want to publish the source.
2. Do not initialize the repository with a README, license, or `.gitignore`—the project already contains its own files.

## 2. Upload the project

1. Download and extract `whatsapp-contact-saver.zip` on your computer. Open a terminal in the extracted `whatsapp-contact-saver` project folder. Confirm the folder contains `settings.gradle.kts`, `gradlew`, `app/`, and the hidden `.github/workflows/build-apk.yml` path.
2. If Git is installed, run the following commands, replacing `YOUR-USERNAME` and `YOUR-REPOSITORY` with your GitHub account and repository names:

   ```sh
   git init
   git add .
   git commit -m "Add WhatsApp Contact Saver Android project"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

3. If GitHub asks you to authenticate, use the browser/device sign-in provided by your Git credential manager or GitHub CLI. A GitHub account password is not accepted for HTTPS Git pushes.
4. If you use GitHub's web upload instead, make sure the workflow file is also uploaded at the exact repository path `.github/workflows/build-apk.yml`. The `.github` directory is hidden by some file pickers, so verify the path in the GitHub repository after uploading.

## 3. Download the APK artifact

1. Open the repository on GitHub and select **Actions**.
2. Open the newest successful **Build Android APK** run for the push to `main` (or select **Run workflow** to start one manually).
3. On the run summary page, scroll to **Artifacts** and select **whatsapp-contact-saver-debug-apk**. GitHub downloads a ZIP containing `app-debug.apk`.
4. Extract that artifact ZIP. The APK inside is the installable file.

## 4. Install it on your Android phone

1. Transfer `app-debug.apk` to the phone or open the successful workflow run in a phone browser and download the artifact there (sign in to GitHub if asked).
2. Open the APK from Downloads or the phone's Files app and tap **Install**.
3. If Android blocks the install, use the prompt to allow the app used to open the file (for example, Files or your browser) to **Install unknown apps**, then retry. The exact Settings labels vary by Android manufacturer.
4. Open WhatsApp Contact Saver, grant Contacts access, select WhatsApp and/or WhatsApp Business, and follow the in-app steps to enable Notification Access.

## Important: debug build

This workflow creates a **debug-signed APK** using `assembleDebug`. It is suitable for personal testing/sideload installation; it is not a Play Store release build. GitHub keeps the uploaded artifact for 14 days, after which you must rerun the workflow to download it again. Each CI run may use a different debug signing key, so uninstall an older CI-installed copy before installing a build signed with a different key if Android reports a signature conflict.
