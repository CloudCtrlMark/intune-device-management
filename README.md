# Intune Device Management Lab

## Goal
Practice managing devices with Microsoft Intune and Microsoft Entra ID in a trial tenant.

## What I did
- Created a dynamic security group for Android devices.
- Enrolled a Windows 11 VM and an iPhone into Intune.
- Set up the Apple MDM push certificate and Managed Google Play.
- Raised the device limit from 5 to 15 and blocked macOS enrollment (course simulation).

## Problem I solved
The MDM user scope was not set to All. I set it to All, disconnected the work account, restarted the VM and enrolled it again.

## Screenshots

### Dynamic group
![Group overview](01-group-overview.png)
![Group rule](02-group-rule.png)

### Enrollment
![MDM user scope](03-mdm-scope.png)
![Enrolled devices](04-enrolled-devices.png)
![Apple push certificate](05-apple-push-cert.png)
![Managed Google Play](06-google-play.png)

### Enrollment restrictions
![Device limit](07-device-limit.png)
![macOS blocked](08-macos-block.png)
