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

## Evidence

- Screen recording: 
`/Evidence/Videos/02-03-04-Messages-Share-Failure.mkv`

## Notes

The issue should be verified with other file types and sharing targets to determine whether it is specific to TXT files or Messages integration.