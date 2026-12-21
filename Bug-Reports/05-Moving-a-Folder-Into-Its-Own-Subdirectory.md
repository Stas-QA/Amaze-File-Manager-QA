# BUG 05: App Allows Moving a Folder Into Its Own Subdirectory

**Severity:** Medium  
**Priority:** Medium  
**Area:** File Management / Cut & Paste  
**Platform:** Android 16  
**Device:** Samsung Galaxy A53

## Description

The application allows moving a parent folder into one of its own subdirectories. This operation should be prevented because it would create an invalid folder hierarchy.

Instead of displaying an error or preventing the operation, the application creates an additional empty folder with the same name inside the selected subdirectory.

The original folder structure and its contents remain unchanged.

## Preconditions

A folder contains a file and an empty subdirectory.

Example:

```text
Storage/
└── Folder 1/
    ├── file.txt
    └── Folder 2/
```

## Steps to Reproduce

1. Open the folder containing `Folder 1`.
2. Select `Folder 1` and choose **Cut**.
3. Open the nested `Folder 2` directory.
4. Choose **Paste**.

## Actual Result

- The application creates a new empty `Folder 1` inside `Folder 2`.
- The original `Folder 1` and its contents remain in their original location.
- No error or warning is displayed.

Resulting structure:

```text
Storage/
└── Folder 1/
    ├── file.txt
    └── Folder 2/
        └── Folder 1/  (empty)
```

## Expected Result

The application should prevent moving a parent folder into its own subdirectory.

An appropriate error message should be displayed, and the original folder structure should remain unchanged.

## Evidence

### Screen recording

<video controls preload="metadata" src="../Evidence/Videos/02-03-04-Messages-Share-Failure.mp4">
  Your browser does not support embedded MP4 video.
</video>

[Open screen recording](../Evidence/Videos/05-Moving-a-Folder-Into-Its-Own-Subdirectory.mp4)

## Notes

No data loss was observed during testing. The issue appears to be related to folder hierarchy validation during the Cut & Paste operation.