# VB-CABLE Virtual Microphone

A Windows desktop mixer that captures only explicitly enabled PC applications and sends their audio to **VB-CABLE Input**. It does not capture physical microphones or system-wide audio. Its optional headphone monitor captures the actual VB-CABLE Input render stream and plays that stream through the selected headphones.

## Requirements

- Windows 10 version 2004 or later
- Rust toolchain with the MSVC Windows target

THE APP CAN TRIGGER WINDOWS DEFENDER WHEN DOWNLOADING THE VB CABLE, IT IS COMPLETELY SAFE AND YOU HAVE TO LET IT IN THE DEFENDER
## Build and run

From this directory, run:

```powershell
cargo build --release
.\virtual-microphone.exe
```

The release build is size-optimized. The executable is placed beside this README.

## Use

1. Click **Refresh devices and apps** to detect connected audio devices and running applications.
2. Select **CABLE Input** as the virtual-microphone output.
3. Optionally select your headphones under **Headphone monitor** to hear the actual VB-CABLE Input signal.
4. Search the **Apps to include** list and check the apps you want. Unchecked apps are not captured.
5. Set the mix volume from 0% to 150% (default 100%) and click **Start**.
6. In Windows or the target application, choose **CABLE Output** as the microphone/recording device.

The mixer uses process-tree loopback for checked apps only; it does not capture global Windows loopback or physical microphones. It includes helper processes started by a checked app and excludes unrelated processes. If an app is already playing through **CABLE Input**, the mixer avoids capturing and reinserting that app, preventing duplicate audio; the headphone monitor then mirrors that cable signal. To monitor apps routed elsewhere, the mixer captures their selected process trees and sends the mix into VB-CABLE Input, then mirrors the cable output. Playback is paced by WASAPI audio-period events with a one-period render buffer. Capture queues are capped at 100 ms and discard oldest samples if a source falls behind, minimizing added latency while keeping memory bounded.

To avoid hearing a direct headphone copy plus the delayed cable-monitor copy, set the selected apps' Windows per-app output device to **CABLE Input**. If the mixer cannot activate a process capture because the app closed or changed state, it reports a warning and continues running instead of stopping the whole mixer.

If VB-CABLE is missing, click **Download and Install VB-CABLE**. The app downloads the driver package from VB-Audio's official download host to `%LOCALAPPDATA%\VirtualMicrophone\VB-CABLE`, extracts it, verifies the setup executable's Authenticode signature, and requests administrator approval to launch the vendor's installer. Review the vendor's license and installation prompts; restart Windows if requested, then refresh the device list. The driver is installed by VB-Audio's signed setup program, not silently by this app.

Checked apps are saved by executable name and apply to matching active audio sessions. The app list is populated from currently running processes; refresh it after launching an app you want to include. The application runs as a Windows GUI program without opening a console window. Device enumeration runs on its own COM-initialized worker thread.



ALL OF THIS WAS MADE WITH COPILOT


courtesy of unuseful cheater
