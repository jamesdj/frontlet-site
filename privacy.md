---
title: Privacy policy
permalink: /privacy/
---

# Frontlet privacy policy

_Last updated: December 19, 2026_

Frontlet is an app for memorizing texts, made by James Jensen. This policy says what data the app
keeps, where it goes, who can see it, how long it's kept and how to delete
it. Questions: **support@frontlet.org**.

## The short version

- You sign in with a username and password and give your birth month and
  year. Frontlet never asks for your email address, real name or phone
  number.
- Your study data (what you're learning, your schedule and your review
  history) is stored on your device and copied to Frontlet's server so
  your devices stay in step.
- Speech recognition runs on your device. Recordings leave the device
  only if you choose to **contribute your data**, which is off unless you
  turn it on.
- Nothing is sold, shared with advertisers or used for advertising. The
  app contains no ads and no third-party analytics or tracking code.
- You can delete your contributed data, or your whole account, from
  Settings at any time.

## What Frontlet keeps

### Your account

- **Username and password.** The password is stored only as a one-way hash,
  on your device and on the server. Your account on the server is keyed by
  a random ID and the username; there is no email address behind it.
- **Birth month and year**, asked when you create the account, to check
  you're 13 or older and to keep contributing off until you're 18. It syncs
  with your settings.
- **Recovery code.** Shown once when you create the account; only a hash is
  kept, on your device.
- **Signed-in sessions** on each device (random tokens that expire after 30
  days without use).

### Your study data

This is what the app needs to work, so it is kept for everyone and synced
to the server whether or not you contribute:

- what you're memorizing: your learning and review queues, items and their
  settings, tags and titles, texts you typed or pasted in, and texts you
  shared into Frontlet from other apps;
- your review schedule (the memory model's state for each item);
- your review history: when you reviewed, what you typed or said (as text),
  how each word was scored, how long you took, the time spent on each step
  and, for each word, when you said or typed it;
- what the app has learned to help you: spot-check plans, the spoken names
  it has heard you use for book titles, and corrections it has learned
  from your reviews to score your voice answers more fairly;
- your settings, including your answers to the data-contribution question,
  the version of the wording you answered, and when.

### Contributed data (only if you turn contributing on)

**Settings → Data and privacy → "Contribute your review data"** is off until
you agree to it, either when you first sign in or later in Settings. While
it's on:

- **Word-level review events** are uploaded: for each word of an attempt,
  how it was scored, the time since you last reviewed it, how long you took,
  the kind of attempt, any hints used and a random device ID. Events recorded while contributing was off
  are never uploaded, even if you turn it on later.
- **Voice recordings.** If you have also allowed the microphone, each
  recording made while you recite or say a reference is saved on your device
  and uploaded with its transcript, the passage it was for, the app version
  and a random device ID. Turning contributing off deletes recordings that
  haven't been uploaded yet.
- **Your answers about recordings**, if you use "Check recordings" to say
  what you actually said where the app may have misheard you.

Contributed data is used to improve Frontlet: to study how the app is
used, to train better scheduling and speech recognition, and to build
features such as recommendations. If you don't contribute, your data is
used only to provide the app to you (your own history can still shape
what the app suggests to you), plus bare counts needed to run the service,
such as the number of accounts and sync errors. Models trained partly on your data may
be shipped to other Frontlet users; your recordings and history themselves
are not shared with them.

### Recordings when you don't contribute

Speech recognition always runs on your device; audio is never sent anywhere
to be transcribed. If you don't contribute, each recording is kept in
memory only until you finish that review (so you can replay parts of it)
and then discarded.

### Feedback you send

When you use **Send feedback** or report a problem with an attempt, the
report is uploaded even if you don't contribute, because sending it is
your choice. It contains your note and the categories you picked, the page
and step you were on, which passage was open, the app version, the
platform, a random device ID (not your name) and, for an attempt report,
the attempt itself: the passage text, what you typed or what the app heard,
your edits and how it was scored. If you contribute, the attempt's
recording goes with it.

### Speech models

The first time you use voice input in a language, the app downloads that
language's speech model and a voice-detection model from GitHub
(github.com). GitHub sees your device's IP address and which file was
downloaded, as with any download; the app sends nothing else. GitHub's
privacy statement covers that request.

## Who processes your data

- **Supabase** (supabase.com) runs Frontlet's server: the database, sign-in
  and file storage for recordings. Data is stored in the United States
  (AWS, Oregon) and is encrypted in transit. Supabase processes it on
  Frontlet's behalf and keeps short-lived request logs, including IP
  addresses, to run and secure the service.
- **GitHub** serves the speech models (above) and hosts this website.
- **Google Play** distributes the app; Google's own policies cover what
  the Play Store collects.

Only Frontlet's developer, James Jensen, can read the server data. Copies of contributed
recordings used for training are kept on the developer's own computer; the
training tools use only data whose contributor is contributing now, under
the current wording, and remove copies that no longer qualify (contributing
turned off, data or account deleted). Backups of the server are kept on the developer's
computer: at most the last three, and each new backup removes from the
older ones what has since been deleted.

Frontlet does not sell data, share it with advertisers or data brokers, or
use it for advertising.

## How long data is kept

Everything above is kept until you delete it (below) or delete the account.
There is no automatic expiry. Data on your device is removed when you
uninstall the app.

## Deleting your data

You can do either from **Settings** in the app.

- **"Delete my contributed data"** (Data and privacy) erases your review
  history, word-level events, saved voice recordings, your answers about
  them and your feedback reports, on this device and on the server. It
  keeps your account, queues, review schedule, texts and settings. Your other
  devices keep their own copies but will never upload anything recorded
  before the deletion.
- **"Delete account"** (Account) deletes the account and everything in it,
  on this device and on the server: queues, schedule, history, texts,
  settings, recordings, feedback reports and the sign-in. If you're
  offline, the server copy is deleted the next time the device is online.
  Other devices signed in to the account delete their copies and sign out
  the next time they sync. The server keeps one record that the account was
  deleted (its random ID and the time, nothing else) so those devices can
  tell. The username becomes free for anyone to take.

Either way, a model already trained with recordings you contributed can't be
untrained, but deleted data is never used for training again.

If you can't use the app, you can ask for deletion by email: see
[Deleting your Frontlet account](/delete-account/).

## Children

Frontlet is for people 13 and older; children under 13 may not create an
account. Contributing is for adults only: if you're under 18, the app keeps
it turned off, so your study data is used only to provide the app to you.
If you believe a child under 13 has created an account, or someone under
18 is contributing, write to support@frontlet.org and the account or its
contributed data will be deleted.

## Changes to this policy

Changes are posted on this page with a new date. If a change affects what
contributing means, the app asks you again before it applies.

## Contact

support@frontlet.org
