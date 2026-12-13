# Privacy Policy — Assault Lab

**Effective date: December 13, 2026**

Assault Lab ("the app") is developed by Mike Gatlin ("we," "I"). This policy
explains what data the app handles and where it goes. The short version: your
data stays on your device unless you explicitly connect a service, and I never
see it.

## What the app collects

**Nothing is sent to me.** Assault Lab has no analytics, no ads, and no
tracking of any kind. I cannot see your workouts, your heart rate, your
identity, or anything else. The only network activity the app performs is
(a) Apple Health (on-device system framework), and (b) Strava, only if you
connect it — see below.

## Data stored on your device

The app stores the following locally on your iPhone:

- Workout sessions (time, distance, speed, pace, heart-rate samples, laps)
- Personal records and challenge attempts
- Your settings (units, heart-rate zones, preferences)
- Optional raw sensor logs (CSV), only if you enable them in Settings

This data stays on your device. Deleting the app deletes the app's copy.
Note: the app's Documents folder is visible in the Files app, so workout
files (and raw CSV logs, when enabled) can be browsed, copied, or shared
from there — as can anything you export. Copies made outside the app are
yours to manage.

## Sign in with Apple

The app uses Sign in with Apple to keep your data separate from other users of
the same device. Apple provides the app with a user identifier and, if you
choose to share them, your name and email. These are stored only on your
device and are not transmitted to me or anyone else. Signing in is optional:
a guest mode stores your data locally on this device only, under a single
local profile, and you can sign in later in Settings to link that data to
your Apple ID.

## Apple Health (HealthKit)

If you grant permission, the app writes your workouts (including distance and
heart-rate samples) to Apple Health. The app reads nothing from Health except
the authorization status you granted. Health data is governed by Apple's
privacy protections and never leaves your device via this app. Health data is
never used for advertising or shared with third parties.

## Strava

If you choose to connect your Strava account, the app uploads your completed
workouts (time, distance, pace, and heart-rate data) directly from your device
to your own Strava account using Strava's official API. This happens only when
you enable auto-upload or tap upload. Your Strava credentials are handled by
Strava's own sign-in page; the app stores its Strava access and refresh
tokens in the iOS Keychain. One technical detail: because Strava's OAuth flow requires a
confidential client secret, the sign-in token exchange and token refresh pass
through a small relay operated by the developer solely to complete that
exchange with Strava. The relay is not used for your workout data, which is
uploaded directly from your device to Strava, and no workout or identity data
is sent to the developer. Data you upload to Strava is governed by
[Strava's privacy policy](https://www.strava.com/legal/privacy).

## Bluetooth

The app connects to your treadmill console and (optionally) a heart-rate strap
over Bluetooth to read live workout metrics. This data is processed on your
device only.

## Data export

You can export your own workouts as CSV, GPX, or JSON at any time. Where that
data goes after export is up to you.

## Children

The app is not directed at children under 13 and collects no data from anyone.

## Changes

If this policy changes, the updated version will be posted at this URL with a
new effective date.

## Contact

Questions? Email: **[SUPPORT EMAIL]**
