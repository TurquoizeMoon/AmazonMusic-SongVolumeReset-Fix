# Amazon Music Auto Volume Fix (Windows 11)



Keep the Amazon Music desktop application's Windows volume at your preferred level when it resets between songs.

This guide documents a workaround tested with **Windows 11**, **NirSoft SoundVolumeView**, **PowerShell**, and **Windows Task Scheduler**. No manual trigger is required.

> \*\*Important:\*\* This script corrects volume every 500 milliseconds; it does not prevent the reset itself. You may hear a brief louder burst before correction. Start playback at a safe listening level.



## Requirements



* Windows 11 and the Amazon Music desktop application
* Windows PowerShell (included with Windows 11)
* [NirSoft SoundVolumeView](https://www.nirsoft.net/~nirsoft/utils/sound_volume_view.html)
* Windows Task Scheduler (included with Windows)



## 1\. Download SoundVolumeView



1. Open the [official SoundVolumeView page](https://www.nirsoft.net/~nirsoft/utils/sound_volume_view.html).
2. Find **Download SoundVolumeView for x64** (use Ctrl+F if needed).
3. Download and extract the ZIP to a permanent folder, such as `C:\\SoundVolumeView`.
4. Confirm `SoundVolumeView.exe` is inside that folder.

Download only from the official site. Scan downloaded files with Microsoft Defender. You do not need to disable antivirus software.



## 2\. Identify Amazon Music's audio session



1. Open Amazon Music and start playing a song.
2. Run `SoundVolumeView.exe`.
3. Locate the **Amazon Music** entries. Multiple sessions may appear, including inactive sessions.
4. Double-click the active Amazon Music entry (often the one showing 50%).
5. Copy its **Command-Line Friendly ID**.
* For one tested setup, the ID was:



```text
Realtek(R) Audio\\Application\\Amazon Music
```



**Do not assume this ID matches your computer.** Your output device and application session may use a different ID.



## 3\. Test the command manually



1. Open the SoundVolumeView folder in File Explorer, click its address bar, type `powershell`, and press Enter.
2. Run this command, replacing the quoted ID \& volume percentage (10) with your own:



```powershell
.\\SoundVolumeView.exe /SetVolume "Realtek(R) Audio\\Application\\Amazon Music" 10
```



3\. Return to SoundVolumeView and press **F5** to refresh. Confirm that the target session changes to **10%, or your preferred volume.**

* If nothing changes, recheck the exact Command-Line Friendly ID and ensure you selected the active session.
* If you use a full executable path containing spaces, PowerShell requires `\&`, for example:



```powershell
\& "C:\\Path With Spaces\\SoundVolumeView.exe" /SetVolume "Realtek(R) Audio\\Application\\Amazon Music" 10
```



## 4\. Create the automatic PowerShell script



1. Open Notepad and paste the following (make sure you make customizations to match your own desired values and folder paths):



```powershell
# Amazon Music Auto Volume Fix
# Place this script next to SoundVolumeView.exe.

$SoundVolumeView = Join-Path $PSScriptRoot "SoundVolumeView.exe"

# Replace this with your own Command-Line Friendly ID.
$AmazonMusic = "Realtek(R) Audio\\Application\\Amazon Music"

$DesiredVolume = 10      # Percent, from 0 to 100
$CheckInterval = 500     # Milliseconds

if (-not (Test-Path -LiteralPath $SoundVolumeView)) {
    throw "SoundVolumeView.exe was not found next to this script."
}

while ($true) {
    \& $SoundVolumeView /SetVolume $AmazonMusic $DesiredVolume
    Start-Sleep -Milliseconds $CheckInterval
}
```



2\. Customize these in the above script:

* `$AmazonMusic`: paste your own Command-Line Friendly ID.
* `$DesiredVolume`: choose a value from `0` to `100`, such as `10` or `20`.
* `$CheckInterval`: default `500` ms; `1000` means once per second.



2\. Save as **`AmazonMusicAutoVolume.ps1`** in the same folder as `SoundVolumeView.exe`. In Notepad, choose **Save as type → All Files** so the filename does not end in `.txt`.

* Example folder contents:



```text
C:\\SoundVolumeView\\
  SoundVolumeView.exe
  AmazonMusicAutoVolume.ps1
```



## 5\. Test the automation



1. Open PowerShell in the SoundVolumeView folder (where .exe is) and run:



```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\\AmazonMusicAutoVolume.ps1"
```



The PowerShell window stays open while the script runs.



2\. Play a song in Amazon Music.

3\. Skip to the next song or manually change the application's volume.

4\. Check whether the volume returns to 10% within roughly half a second.

5\. Press **Ctrl+C** in PowerShell to stop the test before setting up the scheduled task.



The `-ExecutionPolicy Bypass` option applies to this PowerShell process; it does not permanently change the system execution policy. Use it only for a script you have reviewed and trust.



## 6\. Start automatically at Windows sign-in



1. Press **Win+R**, type `taskschd.msc`, and press Enter.
2. Select **Create Task** (not Basic Task).
3. On **General**, name it `Amazon Music Auto Volume`, choose **Run only when user is logged on**, and leave **Run with highest privileges** unchecked.
4. On **Triggers**, click **New**, choose **At log on**, select your account, and click **OK**.
5. On **Actions**, click **New**, choose **Start a program**, and enter the following (also replace `C:\\SoundVolumeView` with the actual folder where you saved both files. Do not include quotation marks in **Start in):**



   **Program/script:**

```text
   powershell.exe
   ```

   **Add arguments:**

```text
   -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File "C:\\SoundVolumeView\\AmazonMusicAutoVolume.ps1"
   ```

   **Start in:**

```text
   C:\\SoundVolumeView
   ```



6. On **Conditions**, uncheck **Start the task only if the computer is on AC power** if you also want it to run on battery.
7. On **Settings**, enable **Allow task to be run on demand** and set **If the task is already running** to **Do not start a new instance**. If present, uncheck **Stop the task if it runs longer than 3 days**, because the script is intended to run continuously.
8. Click **OK** to save.



## 7\. Verify the scheduled task



1. Make sure you stopped the manual script with **Ctrl+C**.
2. Find `Amazon Music Auto Volume` in Task Scheduler, right-click it, and select **Run**.
3. Play and skip songs in Amazon Music. Confirm that its application volume returns to your chosen value.
4. You can close the SoundVolumeView GUI and any *manual* PowerShell window; the scheduled task runs its own instance.
5. Sign out and back in to verify the logon trigger.



## Stop, disable, or remove the automation



1. Open Task Scheduler and select `Amazon Music Auto Volume`.
2. To stop the currently running instance, right-click and choose **End**.
3. To prevent future automatic launches, right-click and choose **Disable**.
4. To remove it entirely, choose **Delete**. You can then remove the script and SoundVolumeView folder if no longer needed.



Disabling a task does not necessarily stop an instance that is already running; use **End** as well.



## Troubleshooting



* **The command does nothing:** Check that the target ID exactly matches the **Command-Line Friendly ID** of the active Amazon Music session. Refresh SoundVolumeView with F5. Make sure Amazon Music is playing.
* **The volume fix stopped after changing speakers/headphones:** Different audio devices may use different IDs. Repeat step 2 and update `$AmazonMusic`.
* **The scheduled task doesn't work:** Check the paths under **Actions**, the **Start in** folder, and the Task Scheduler **Last Run Result**. Run the script manually to see errors.
* **The task stops after a few days:** In the task's **Settings**, disable any automatic runtime limit.
* **Volume briefly jumps to 50%:** The workaround is periodic, not instantaneous. A shorter interval may reduce the delay but cannot guarantee no audible spike.
* **I want to adjust Amazon Music's volume manually:** Stop or disable the task first; otherwise the script will overwrite manual changes on its next cycle.



## Limitations



* This workaround was verified on one Windows 11 setup, not every Amazon Music release or audio configuration.
* It repeatedly applies the chosen volume instead of listening for song-change events.
* It may need a new Command-Line Friendly ID when you switch audio devices.
* It affects the specified application session, not the system master volume.
* It can briefly allow a louder level before correction.



## Credits and disclaimer



* [NirSoft SoundVolumeView](https://www.nirsoft.net/~nirsoft/utils/sound_volume_view.html), by Nir Sofer
* [Microsoft PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
* [Windows Task Scheduler documentation](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page)



This is an unofficial community workaround, not affiliated with Amazon, NirSoft, or Microsoft. SoundVolumeView is not redistributed here; download it from NirSoft's official website.

