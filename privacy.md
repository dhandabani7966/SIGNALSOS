# SignalSOS Play Store Submission Checklist

Last reviewed: `2026-03-30`

This checklist matches the current app flow in this project.

## 1. Current App Behavior

- Monitoring starts only after the user taps `Start Monitoring`.
- Monitoring runs as a foreground service with a persistent notification.
- Accident detection uses accelerometer impact plus stillness logic.
- After detection, the app shows a 30-second countdown with cancel support.
- After the countdown ends, the app automatically sends the emergency SMS and opens the fullscreen emergency alert screen.
- The fullscreen screen lets the user:
  - place a direct phone call to the primary contact after the user taps CALL
  - dismiss the alert
- Calls are never placed automatically.
- The app requests `SEND_SMS` and `CALL_PHONE`.

## 2. Play Review Note

The app still avoids automatic calling, but it now uses direct `SEND_SMS` again for the emergency workflow.

- `SEND_SMS` is a restricted Google Play permission.
- Physical safety / emergency use may qualify for review, but approval is not guaranteed.
- The Play listing, in-app disclosure, privacy policy, and reviewer notes must all clearly say that emergency SMS is sent automatically after the countdown.

## 3. What To Put In Play Console

### Privacy Policy

Your public privacy policy should say:

- the app stores emergency contacts, settings, trusted places, and detection history on device
- location is used only to generate the emergency map link and support trusted places
- the app can automatically send an SOS message to saved contacts after the countdown
- the app can place a direct call to the saved primary contact after explicit user action
- the app does not sell data
- the app does not use advertising SDKs or analytics sharing

### Data Safety

Recommended declaration guidance:

- Data types:
  - location
  - user-provided phone numbers
  - optional app settings entered by the user
- Purpose:
  - app functionality
  - safety / emergency assistance
- Data sharing:
  - no developer-side sharing if you do not send data to your own server or third-party SDKs
- Data sale:
  - no
- Data storage:
  - primarily on-device

### App Description

Use wording like:

- `Detects possible falls or crashes`
- `Starts a visible 30-second emergency countdown`
- `Automatically sends an SOS message to your saved contacts`
- `Lets you place a direct call to your primary contact from the emergency screen`
- `Shows a persistent notification while monitoring is active`

Do not say:

- `Automatically places emergency calls`
- `Connects to emergency services`
- `Shares audio with emergency services`

## 4. Reviewer Notes Template

Paste something like this into Play Console reviewer notes:

`SignalSOS is a personal safety app. Monitoring starts only after the user explicitly taps Start Monitoring. While active, the app runs a foreground service with a persistent notification. If a possible fall or crash is detected, the app shows a visible 30-second countdown with an alarm and cancel option. After the countdown, the app automatically sends an emergency SMS with the user's location to saved contacts and opens a fullscreen emergency screen. The app does not place calls automatically. The CALL action places a direct call to the primary contact only after explicit user interaction.`

## 5. Manual Checks Before Upload

- Build succeeds
- Lint succeeds
- `targetSdk` is 35
- privacy policy URL is public and reachable
- store listing wording matches the actual app flow
- screenshots do not claim emergency-service integration
- screenshots do not claim automatic calling or emergency-service integration
- prominent in-app disclosure appears before monitoring starts
- fullscreen emergency screen works on a real device
- emergency SMS is sent automatically on a real device with a working SIM
- direct call starts when CALL is pressed on a real device with call permission granted

## 6. Files To Keep In Sync

- `EmergencyPulse/app/src/main/AndroidManifest.xml`
- `EmergencyPulse/app/src/main/java/alert/zenox/rescuesignal/MainActivity.java`
- `EmergencyPulse/app/src/main/java/alert/zenox/rescuesignal/AccidentDetectionService.java`
- `EmergencyPulse/app/src/main/java/alert/zenox/rescuesignal/EmergencyAlertActivity.java`
- `EmergencyPulse/app/src/main/java/alert/zenox/rescuesignal/HistoryActivity.java`
- `EmergencyPulse/app/src/main/res/layout/activity_privacy_policy.xml`

If the app behavior changes again, update this file, the in-app privacy text, and the Play Console listing together.IÃ¢â‚¬â„¢m checking the emergency alert path in the service and notification setup first, because this behavior usually comes from how full-screen intent is being launched when the device is unlocked but the app is in the background.


