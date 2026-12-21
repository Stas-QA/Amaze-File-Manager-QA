# BUG 01: Folder Navigation Displays a Non-Existent Folder After Renaming

**Application:** Amaze File Manager
**Platform:** Android
**Device:** Samsung Galaxy A53
**OS:** Android 16
**Test Type:** Functional Testing 
**Severity:** Minor
**Priority:** Medium
**Status:** New

## Summary

After renaming a folder, swiping left while viewing the renamed folder opens a non-existent folder with its previous name. The folder contents are not displayed.

## Preconditions

- Amaze File Manager is installed.
- The application has the necessary file access permissions.
- A folder containing at least one file is available.

## Steps to Reproduce

1. Create a folder containing at least one file, or use an existing folder with files.
2. Open the folder and check its contents.
3. Navigate back to the parent directory.
4. Rename the folder.
5. Open the renamed folder.
6. Swipe left to navigate.

## Actual Result

The application displays a folder with its previous name, which no longer exists under that name. The folder appears empty, and its original file is not visible.

## Expected Result

The application should not display a non-existent folder with its previous name.

Navigation should remain consistent with the current folder structure, and the renamed folder and its contents should be accessible.

## Attachments

### Screen recording

<video controls preload="metadata" src="../Evidence/Videos/01-Folder-Rename-Navigation.mp4">
  Your browser does not support embedded MP4 video.
</video>

[Open screen recording](../Evidence/Videos/01-Folder-Rename-Navigation.mp4)

- Screenshots:

### Folder before rename

![Folder before rename](../Evidence/Screenshots/01-01-Folder-Before-Rename.png)

### Old folder name after swipe

![Old folder name after swipe](../Evidence/Screenshots/01-02-Old-Folder-After-Swipe.png)

## Notes

The issue concerns folder navigation after renaming. Further testing is required to determine overall behavior of swipes into the folders.