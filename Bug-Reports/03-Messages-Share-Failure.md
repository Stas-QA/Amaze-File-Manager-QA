# BUG 03: Selecting Messages Does Not Initiate File Sharing

**Application:** Amaze File Manager
**Platform:** Android
**Device:** Samsung Galaxy A53
**OS:** Android 16
**Feature:** File Sharing
**Test Type:** Functional / Integration Testing
**Severity:** Major
**Priority:** Medium
**Status:** New

## Summary

Selecting Messages from the Share menu does not initiate the sharing process. The Share dialog is dismissed without opening the Messages application.

## Preconditions

- Amaze File Manager is installed.
- Messages is installed and available on the device.
- A TXT file is available for sharing.

## Steps to Reproduce

1. Open Amaze File Manager.
2. Locate a TXT file.
3. Tap the three-dot menu next to the file.
4. Select **Share**.
5. Select **Messages** from the available sharing targets.

## Actual Result

The Share dialog is dismissed. The Messages application does not open, and no message composition screen is displayed.

## Expected Result

The Messages application should open and initiate the sharing workflow, allowing the user to select a recipient and share the file or its supported content.


## Logcat Analysis

**Target application:** Google Messages  
**Test file:** `Test.txt`  
**Date:** 2026-12-21

### Relevant Logcat Events

**1. Share Intent received by Google Messages**

```text
12-21 13:07:00.304
Share intent received
action=android.intent.action.SEND
type=*/*
uri=content://com.amaze.filemanager/...
```

**2. Exception while processing the shared file**

```text
12-21 13:07:00.310
Key android.intent.extra.STREAM expected ArrayList
but value was a android.net.Uri$HierarchicalUri

12-21 13:07:00.311
java.lang.ClassCastException:
android.net.Uri$HierarchicalUri cannot be cast to java.util.ArrayList
```

**3. Share intent processing failure**

```text
12-21 13:07:00.325
IntentConverter: Unsupported content type
defaultType=*/*
finalType=text/plain

12-21 13:07:00.403
Converted draft was null for share intent
```

### Preliminary Analysis

Google Messages receives the share intent from Amaze but fails to process the shared file.

The log contains a `ClassCastException` related to `android.intent.extra.STREAM`, followed by a failure to create the message draft.

The available evidence suggests a possible compatibility issue between Amaze's share intent and Google Messages' handling of incoming file-sharing requests.

Further testing with other target applications is required to determine whether the issue is specific to Google Messages.



## Evidence

### Screen recording

<video controls preload="metadata" src="../Evidence/Videos/02-03-04-Messages-Share-Failure.mp4">
  Your browser does not support embedded MP4 video.
</video>

[Open screen recording](../Evidence/Videos/02-03-04-Messages-Share-Failure.mp4)

### Logs

[Error Log](../Evidence/Logs/android-log.txt)

## Notes

The issue should be verified with other file types and sharing targets to determine whether it is specific to TXT files or Messages integration.