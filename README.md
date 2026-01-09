# Detox Android Setup – FOLLOW EXACTLY (NO SKIPPING)

This document is a **recipe-style setup guide**.  
Do **not** skip steps.  
Do **not** install anything extra.  
If your screen or output differs, **STOP** and contact Archita.

---

## RULES (MANDATORY)
- Follow steps in the same order as written
- Do not change commands
- Do not use a different terminal unless specified
- Verification steps are compulsory
- If a step fails, do NOT continue

---

## PHASE 0: SYSTEM CHECK (NO INSTALLATION)

### Step 0.1 – Check Windows Version
1. Press `Windows + R`
2. Type `winver`
3. Press Enter
4. Confirm **Windows 10 or Windows 11**
5. Close the window

Expected result: A window showing Windows version 10 or 11.

---

### Step 0.2 – Check Free Disk Space
1. Open **This PC**
2. Right-click **Local Disk (C:)**
3. Click **Properties**
4. Confirm **at least 20 GB free**
5. Click **OK**

---

### Step 0.3 – Check Internet
1. Open **Google Chrome**
2. Go to `https://www.google.com`
3. Page should load within a few seconds

---

## PHASE 1: INSTALL NODE.JS

### Step 1.1 – Download Node.js
1. Open Chrome
2. Go to `https://nodejs.org`
3. Click the green button **LTS**
4. Click **Save** if prompted
5. Wait for download to complete

---

### Step 1.2 – Install Node.js
1. Press `Ctrl + J`
2. Double-click the downloaded `.msi` file
3. Click **Next**
4. Click **Next** (do NOT change install path)
5. Tick **Automatically install necessary tools**
6. Click **Next**
7. Click **Install**
8. If permission popup appears → click **Yes**
9. Wait until installation finishes
10. Click **Finish**

---

### Step 1.3 – Verify Node.js
1. Press `Windows + R`
2. Type `cmd`
3. Press Enter
4. Type:
node -v

5. Press Enter
6. A version number must appear
7. Type:npm -v
8. Press Enter
9. A version number must appear
10. Close Command Prompt

If versions do NOT appear → STOP.

---

## PHASE 2: INSTALL ANDROID STUDIO

### Step 2.1 – Download Android Studio
1. Open Chrome
2. Go to `https://developer.android.com/studio`
3. Click **Download Android Studio**
4. Accept terms
5. Click **Download**
6. Wait for download to finish

---

### Step 2.2 – Install Android Studio
1. Press `Ctrl + J`
2. Double-click installer
3. Click **Next**
4. Ensure BOTH are checked:
- Android Studio
- Android Virtual Device
5. Click **Next**
6. Click **Next** (keep default path)
7. Click **Install**
8. Wait (5–10 minutes)
9. Click **Finish**

---

### Step 2.3 – First Launch Setup
1. Android Studio opens
2. Select **Do not import settings**
3. Click **OK**
4. Click **Next**
5. Choose **Standard**
6. Click **Next**
7. Click **Finish**
8. Wait until loading completes

---

## PHASE 3: CREATE ANDROID EMULATOR

### Step 3.1 – Open Device Manager
1. In Android Studio, click **More Actions**
2. Click **Device Manager**
3. Click **Create Device**

---

### Step 3.2 – Create Virtual Device
1. Select **Phone**
2. Select **Pixel 4**
3. Click **Next**
4. Choose system image **API 30 or higher**
5. If **Download** appears → click it
6. Wait for download
7. Click **Next**
8. Click **Finish**

---

### Step 3.3 – Start Emulator
1. Click ▶ (Play button) next to device
2. Wait until Android home screen appears
3. Keep emulator running

---

## PHASE 4: ENVIRONMENT VARIABLES (CRITICAL)

### Step 4.1 – Copy SDK Path
1. In Android Studio, open **Settings**
2. Go to **Android SDK**
3. Copy **SDK Location**
4. Paste it temporarily in Notepad

---

### Step 4.2 – Set ANDROID_HOME
1. Press `Windows + R`
2. Type `sysdm.cpl`
3. Press Enter
4. Open **Advanced** tab
5. Click **Environment Variables**
6. Under **System variables**, click **New**
7. Variable name:
ANDROID_HOME
8. Variable value: paste SDK path
9. Click **OK**

---

### Step 4.3 – Update PATH
1. Under **System variables**, select `Path`
2. Click **Edit**
3. Click **New**
4. Paste:
%ANDROID_HOME%\platform-tools
5. Click **OK**
6. Click **OK**
7. Click **OK**

---

### Step 4.4 – Verify ADB
1. Open Command Prompt
2. Type:
adb devices
3. Press Enter
4. Emulator must appear as **device**

If emulator is NOT listed → STOP.

---

## PHASE 5: INSTALL VS CODE

### Step 5.1 – Install VS Code
1. Go to `https://code.visualstudio.com`
2. Click **Download for Windows**
3. Run installer
4. Keep default options
5. Tick:
- Add to PATH
- Open with Code
6. Click **Install**
7. Click **Finish**

---

## PHASE 6: CREATE DETOX PROJECT

### Step 6.1 – Create Project Folder
1. Open File Explorer
2. Go to **Documents**
3. Create folder:
detox-android
4. Open the folder

---

### Step 6.2 – Open Terminal
1. Right-click inside folder
2. Click **Open in Terminal**
3. Ensure **Command Prompt** opens

---

### Step 6.3 – Create Detox App
1. Type:npx create-detox-app
2. Press Enter
3. Select:
- React Native
- Android
4. Wait 5–10 minutes
5. Do NOT close terminal

---

## PHASE 7: BUILD AND RUN TEST

### Step 7.1 – Build App
1. Type:npm run android
2. Press Enter
3. Wait until build completes

---

### Step 7.2 – Run Detox Test
1. Type:npx detox test
2. Press Enter
3. Test must pass without errors

---

## SUCCESS CRITERIA

Setup is successful ONLY if:
- Emulator runs
- `adb devices` shows emulator
- Detox test completes successfully

If all conditions are met → Setup Complete.



