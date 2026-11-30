# PS4 PlayTime – User Manual

**Version:** 1.0  
**Platform:** Windows 10/11 and PlayStation 4  
**Project:** PS4 PlayTime  
**Developer:** Savigonn

---

## 1. Introduction

PS4 PlayTime is a game time tracking application designed for PlayStation 4.

The application automatically detects gaming sessions, tracks playtime, and organizes game information in a centralized dashboard.

Its goal is to provide a simple and convenient way to monitor gaming activity without manually recording every session.

## 2. Requirements

Before using PS4 PlayTime, make sure you have:

### PC Requirements
- Windows 10 or Windows 11.
- PS4 PlayTime installed on your computer.
- A working network connection.
- PC and PS4 connected to the same local network.

### PlayStation 4 Requirements
- A compatible PlayStation 4 console.
- GoldHEN installed.
- FTP server enabled.
- FTP connection available on port `2121`.

## 3. Installation

1. Download the latest PS4 PlayTime release.
2. Extract the downloaded ZIP archive.
3. Open the extracted folder.
4. Locate and launch the Windows application.
5. Allow the application through Windows Firewall if prompted.

## 4. Connecting Your PlayStation 4

PS4 PlayTime provides connection options to communicate with your console.

### Connect to Last PS4

Use this option to reconnect to the last successfully detected PlayStation 4.

### Find PS4 Automatically

Use this option to search for a compatible PlayStation 4 on your local network.

For the connection to work correctly:

- Make sure your PS4 is turned on.
- Make sure GoldHEN is running.
- Make sure the FTP server is enabled.
- Verify that your PC and PS4 are connected to the same network.

The default FTP port is `2121`.

## 5. Automatic Playtime Tracking

Once the console is connected, PS4 PlayTime monitors gaming activity automatically.

The application is designed to:

- Detect when a game is running.
- Automatically register newly detected games.
- Track gaming session duration.
- Associate detected sessions with their corresponding games.
- Save playtime information for future reference.

There is no need to manually add every game to the library.

### Tracking Intervals

The application uses the following internal intervals:

| Operation | Interval |
|---|---:|
| Console detection | 10 seconds |
| Game metadata retry | 30 seconds |

These intervals help maintain updated information while avoiding unnecessary repeated requests.

## 6. Game Information

PS4 PlayTime uses game identification information, such as Title IDs, to associate detected games with their metadata.

When available, metadata services can provide information such as:

- Game title.
- Game identification.
- Game artwork.

Newly detected games can be registered automatically.

## 7. Gaming Sessions

A gaming session represents a period during which a game is detected as active.

The application monitors the console's current state to determine when a session should end.

Returning to the PS4 main menu (`MAIN_MENU`) is used as a session-ending condition.

This allows playtime records to reflect actual gaming activity more accurately.

## 8. Troubleshooting

### PS4 Not Detected

Try the following:

1. Check whether your PS4 is powered on.
2. Verify that GoldHEN is running.
3. Make sure the FTP server is enabled.
4. Confirm that both devices are connected to the same local network.
5. Verify that FTP port `2121` is available.

### Games Are Not Appearing

- Make sure the console is connected successfully.
- Wait for the automatic detection process.
- Check whether the game has been identified correctly.
- Allow time for metadata retrieval.

### Connection Problems

- Restart the FTP service on your PS4.
- Check your Windows Firewall settings.
- Verify your network connection.
- Try reconnecting to the console.

## 9. Frequently Asked Questions

**Does PS4 PlayTime require manual game registration?**

No. The application is designed to register games automatically when they are detected for the first time.

**Does it require Discord?**

No. Discord integration is not required.

**Does it work over Wi-Fi?**

Yes, provided that the PC and PS4 can communicate over the same local network.

**Which FTP port does it use?**

The default FTP port is `2121`.

**Does it support automatic playtime tracking?**

Yes. Automatic game detection and session tracking are core features of the project.

## 10. Credits

Developed by **Savigonn**.

PS4 PlayTime is an independent project created to provide a dedicated playtime tracking experience for PlayStation 4 users.

---

**GitHub Repository:**  
https://github.com/Savigonn/PS4-PlayTime

*Thank you for using PS4 PlayTime!*
