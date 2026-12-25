# Alfiebit Privacy Policy

**Last updated:** December 25th, 2026

Alfiebit is a personal budgeting, workout, and nutrition app built by a single developer (me). This page explains what data Alfiebit collects, why, and how it's handled — in plain terms, matching what the app actually does.

## Table of Contents
1. [Overview](#1-overview)
2. [Data you provide](#2-data-you-provide)
3. [Health & fitness data](#3-health--fitness-data)
4. [Camera](#4-camera)
5. [Face ID / device lock](#5-face-id--device-lock)
6. [Storage & iCloud sync](#6-storage--icloud-sync)
7. [Analytics](#7-analytics)
8. [Advertising](#8-advertising)
9. [Subscriptions & payment](#9-subscriptions--payment)
10. [Data sharing & sale](#10-data-sharing--sale)
11. [Retention & deletion](#11-retention--deletion)
12. [Changes to this policy](#12-changes-to-this-policy)
13. [Contact](#13-contact)

## 1. Overview

Alfiebit helps you track your finances, workouts, and nutrition in one app. It's built and maintained by a single independent developer — not a company with a data-monetization business model. The short version: your financial, workout, and nutrition data stays on your device and in *your own* private iCloud account. Nothing you enter into Alfiebit is sold, and it isn't shared with anyone for advertising.

## 2. Data you provide

When you use Alfiebit, you may enter:

- **Finance data** — income, bills, spending categories, transactions, retirement planning, and savings/investment balances you enter manually.
- **Workout data** — exercise templates, logged sets, and workout sessions you create.
- **Nutrition data** — food entries, either typed in, searched, or scanned via barcode.
- **Books data** — book tracking, goal entries.
- **Restaurants data** — local restaurants, review scores, notes.
- **Account basics** — your name and a stable identifier from Sign in with Apple, used only to keep your account signed in on this device.

None of this is sent to a server we operate — Alfiebit has no backend of its own. It's stored on your device and synced across your devices using your personal iCloud account, exactly like Apple's own apps (Notes, Reminders) do.

## 3. Health & fitness data

If you enable it, Alfiebit reads your step count and logged cardio workouts from Apple Health (HealthKit) to credit them toward your weekly goals. Alfiebit does **not** write anything back to Health.

> **HealthKit data is never used for advertising or analytics, and is never sold to data brokers or advertising platforms** — this applies even if you also see ads elsewhere in the app, and it's a commitment independent of what any other section of this policy says about analytics or advertising.

You control this permission at any time in iOS Settings → Privacy & Security → Health → Alfiebit.

## 4. Camera

Alfiebit uses your camera only to scan food barcodes when you tap the scan button in Nutrition. The camera feed is processed on-device to read the barcode; Alfiebit does not save photos or video, and nothing from the camera is transmitted anywhere.

## 5. Face ID / device lock

If you turn on "Require Face ID" in Settings, Alfiebit asks iOS to verify you with Face ID, Touch ID, or your device passcode before showing your data after the app is backgrounded. This check happens entirely on your device through Apple's LocalAuthentication framework — Alfiebit never receives or stores any biometric data itself.

## 6. Storage & iCloud sync

Alfiebit stores your data using Apple's SwiftData framework, backed by your personal iCloud account (CloudKit private database). That means:

- Your data syncs between your own devices signed into the same iCloud account.
- We — the developer of Alfiebit — cannot see, access, or download your data. It never passes through a server we control.
- Apple's iCloud terms and security practices govern that sync layer; see Apple's own privacy documentation for details.

## 7. Analytics

Alfiebit uses [TelemetryDeck](https://telemetrydeck.com), a privacy-focused analytics service, to understand broad usage patterns — for example, how many devices logged a workout this week. Signals are tied to an anonymous, device-derived identifier, not to your name, account, or any of your finance/health/nutrition content. TelemetryDeck cannot be used to identify you personally.

## 8. Advertising

If you haven't subscribed to Alfiebit Plus, Alfiebit shows banner ads served by Google AdMob — but only on the Nutrition and Workouts tabs. Finances and Overview never show ads, regardless of subscription status.

Google's AdMob SDK may use a device or advertising identifier to personalize and measure those ads — this is considered "tracking" under Apple's App Tracking Transparency (ATT) framework, so iOS will prompt you for permission the first time you reach an ad-eligible screen. Declining still shows ads, just less targeted ones.

> This identifier is tied to your device for advertising purposes only — it is **never linked to your identity, your Alfiebit account, or any finance, workout, or nutrition data** you log in the app.

See [Google's advertising policy](https://policies.google.com/technologies/ads) for how Google itself handles that data.

## 9. Subscriptions & payment

Alfiebit Plus ($3.99/month) removes ads and is sold as an auto-renewing subscription through Apple's App Store. All payment processing is handled entirely by Apple — Alfiebit never sees or stores your payment details. Alfiebit only receives confirmation from Apple's StoreKit that your subscription is active, which it uses to hide ads.

## 10. Data sharing & sale

We do not sell your data. We do not share your finance, workout, nutrition, or health data with third parties for their own marketing purposes. The only outside parties involved in running Alfiebit are:

| Service | Purpose | What it sees |
|---|---|---|
| Apple (iCloud/CloudKit) | Storing & syncing your data | Encrypted app data, tied to your Apple ID |
| Apple (Sign in with Apple) | Account sign-in | Name, stable user identifier |
| Apple (StoreKit) | Subscription billing | Purchase & payment info — Apple only |
| TelemetryDeck | Anonymous usage analytics | Anonymous device signal, no content |
| Google AdMob | Displaying & personalizing ads (free tier) | Device/ad identifier (with your ATT permission), ad interactions — never your identity or in-app data |

## 11. Retention & deletion

Your data stays in your private iCloud account for as long as you keep the app installed and signed in. To delete it:

- Delete individual entries directly within Alfiebit, or
- Sign out (Settings → Sign out) to remove local access on that device, or
- Delete the app, then remove its iCloud data via iOS Settings → [your name] → iCloud → Manage Storage → Alfiebit, which permanently deletes it from iCloud.

## 12. Changes to this policy

If this policy changes in a meaningful way, the "last updated" date at the top of this page will update. Continued use of Alfiebit after a change means you accept the revised policy.

## 13. Contact

Questions about this policy or your data? Reach the developer directly at [zkrauch@gmail.com](mailto:zkrauch@gmail.com).
