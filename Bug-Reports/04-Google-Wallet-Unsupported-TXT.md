# BUG 04: Google Wallet Is Displayed as a Sharing Target for an Unsupported TXT File

**Application:** Amaze File Manager
**Platform:** Android
**Device:** Samsung Galaxy A53
**OS:** Android 16
**Feature:** File Sharing
**Test Type:** Functional / Integration Testing
**Severity:** Minor
**Priority:** Low
**Status:** New

## Summary

Google Wallet is displayed as an available sharing target when attempting to share a TXT file. However, selecting Google Wallet results in an unsupported format message.

## Preconditions

- Amaze File Manager is installed.
- Google Wallet is installed and available on the device.
- A TXT file is available for sharing.

## Steps to Reproduce

1. Open Amaze File Manager.
2. Locate a TXT file.
3. Tap the three-dot menu next to the file.
4. Select **Share**.
5. Select **Google Wallet** from the available sharing targets.

## Actual Result

Google Wallet opens or responds with a message indicating that the selected file format is not supported.

## Expected Result

Applications that cannot process the selected file type should not be presented as suitable sharing targets.

## Evidence

### Screen recording

<video controls preload="metadata" src="../Evidence/Videos/02-03-04-Messages-Share-Failure.mp4">
  Your browser does not support embedded MP4 video.
</video>

[Open screen recording](../Evidence/Videos/02-03-04-Messages-Share-Failure.mp4)

### Screenshot

![Google Wallet unsupported TXT format](../Evidence/Screenshots/04-01-Google-Wallet-Unsupported-TXT.png)

## Notes

Further investigation is required to determine if the issue is related to the MIME type supplied by Amaze File Manager.