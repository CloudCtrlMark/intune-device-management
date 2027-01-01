# Intune Device Management Lab

## Goal
Practice managing devices with Microsoft Intune and Microsoft Entra ID in a trial tenant.

## What I did
- Created a dynamic security group for Android devices.
- Enrolled a Windows 11 VM and an iPhone into Intune.
- Set up the Apple MDM push certificate and Managed Google Play.
- Raised the device limit from 5 to 15 and blocked macOS enrollment (course simulation).
- Created a compliance policy for a New York group.
- Created a Conditional Access policy for high-risk Android sign-ins.

## Problem I solved: enrollment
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

## Compliance policy
Created a Windows 10/11 compliance policy requiring a firewall, antivirus and antispyware, and assigned it to a New York group that I created in Microsoft Entra ID.

![Compliance settings](09-compliance-settings.png)
![Compliance status](10-compliance-status.png)

## Problem I solved: failed sync
An Intune sync failed with error 0x80072ee7. A DNS lookup timed out, and `ipconfig /all` showed a duplicate IP address. I ran `ipconfig /release` and `ipconfig /renew`, synced successfully, and the device reported Compliant.

![Duplicate IP address](11-duplicate-ip.png)
![Release and renew fixes the address](12-ip-renewed.png)

## Conditional Access policy
Created a policy that blocks access from Android devices when both user risk and sign-in risk are high. I excluded my own account to avoid a lockout. After the exercise, I turned the policy off and re-enabled security defaults.

![Conditional Access policy](13-conditional-access.png)
