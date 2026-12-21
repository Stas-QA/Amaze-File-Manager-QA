# BUG 02: Duplicate Share Targets Are Displayed in the Share Menu

**Application:** Amaze File Manager
**Platform:** Android
**Device:** Samsung Galaxy A53
**OS:** Android 16
**Feature:** File Sharing
**Test Type:** Functional / UI Testing
**Severity:** Minor
**Priority:** Medium
**Status:** New

## Summary

The Android Share menu displays duplicate entries for several applications when sharing a TXT file from Amaze File Manager.

## Preconditions

- Amaze File Manager is installed.
- A TXT file is available on the device.
- The device has applications capable of receiving shared content.

## Steps to Reproduce

1. Open Amaze File Manager.
2. Locate a TXT file.
3. Tap the three-dot menu next to the file.
4. Select **Share**.
5. Review the list of available sharing targets.

## Actual Result

The Share menu displays duplicate entries for several applications, including:

- Print (displayed twice)
- Messages (displayed twice)
- Google Wallet (displayed twice)

## Expected Result

Each available sharing target should be displayed only once, without duplicate entries.

## Evidence

### Screen recording

<video controls preload="metadata" src="../Evidence/Videos/02-03-04-Messages-Share-Failure.mp4">
  Your browser does not support embedded MP4 video.
</video>

[Open screen recording](../Evidence/Videos/02-03-04-Messages-Share-Failure.mp4)

### Screenshot

![Duplicate share targets](../Evidence/Screenshots/02-01-Duplicate-Share-Targets.png)

## Notes

Further investigation is required to determine whether the duplicate entries originate from Amaze File Manager, Android's Sharesheet, or the applications registered as sharing targets.