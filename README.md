> [!IMPORTANT]
> ## A standalone version of qaLink is in development!
> **This is V1 of a project that took considerable time, effort and expertise to build,** despite what some people might think, and this is only the beginning; I started working on a standalone app with its own streaming pipeline. This gives me full control over everything instead of constantly having to work around Steam Link and the Frame itself. Relying on those was limiting what I could implement, and some features would have been Frame only. It will be released on Steam and will also be available for Quest headsets.\
> <sub>*PS: One purchase = every headset. Get it on Steam, and you're covered on Quest too (or any other supported platform)*</sub>
>
> qaLink started as a passion project. I simply wanted to make Steam Frame streaming more bearable for myself, using my experience with video encoding. Some people found it useful, and some chose to support my work through voluntary tips. I'm grateful for that.
>
> I chose to keep my software proprietary (especially with the direction it's now taking). Not everything has to be handed out on a silver plate. Just like any other form of creative work, some people value their vision and most importantly their ownership in what they create. You don't have to agree with that, and you certainly don't have to use my software. But mass harassment, defamation and spreading false claims because of that decision are not acceptable.
>
> Unauthorized redistribution or use of any original part of this software, including its code, patches, implementations and underlying research, may result in legal action. This does not apply to third-party technologies used under their respective licenses. Individuals involved in defamation and cyber harassment have also been reported to the relevant authorities.
>
> To everyone who just wants to enjoy VR and improve their streaming experience, thank you for being here. I'm sorry you have to see any of this. Feel free to carry on and enjoy the software (and what's coming next)

> [!WARNING]
> **Beware of [RuBi](https://github.com/Minty245/RuBi).** It is a full AI slop project that copies features from qaLink,
> made by the same people who harassed me for the points explained above. The "Faster Recovery" and "No
> Slow Reset" patches are taken from qaLink, with my same patch sites and values (and name)
> [see for yourself](https://github.com/Minty245/RuBi/blob/19127a78e3a7d294ff99c266493de66667b1fad2/pc/driver/vrlink_patch.h#L37-L46).
> A feature from my private contributor preview build might have been copied in RuBi too, I am looking into it
>
> As for qaLink Standalone Streamer: I am waiting for Valve to verify my tax information on Steamworks before I can make its
> Steam page. I can already tell you it will set a new bar for PCVR streaming. If you have missed the quality of a
> wired headset, you will love it!
> #### 2026-12-10


# qaLink
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&logoColor=white)](https://discord.gg/Jf5VzNHTuc)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/jamess4rt)

qaLink (pronounced "kayLink") is a plug-and-play SteamVR driver that makes Steam Link a lot more stable and better looking. It lets you bypass the dongle limitations, switch the video codec to H.264, and does a few other things

My goal is that you don't have to tinker much: good defaults, no cargo culting, fewer issues. And BYE to Virtual Desktop!

For context: I'm an AV1 contributor and one of the admins in the main AV1 community server

![qaLink 1.0.1 window while streaming](.github/images/qalink.png)

<img src=".github/images/client-pairing.jpg" width="49%" alt="qaLink Client 1.0.0 in the headset, before pairing"> <img src=".github/images/client-streaming.jpg" width="49%" alt="qaLink Client 1.0.0 in the headset while streaming">
#
### Early reactions to qaLink 1.0.0
<p align="center"><img src=".github/images/reviews-montage.png" width="100%" alt="Tester reviews of qaLink"></p>

#

<p align="center"><img src=".github/images/comparison.png" width="100%" alt="Steam Link (left) vs qaLink (right), Compressed Steam Frame screenshot; the difference is larger in the headset."></p>
<p align="center"><img src=".github/images/comparison-2.png" width="100%" alt="Steam Link (left) vs qaLink (right), Compressed Steam Frame screenshot; the difference is larger in the headset."></p>
<p align="center"><em>Steam Frame screenshot (compressed). The difference is even bigger in the headset</em></p>

## Requirements

- Windows 10/11
- SteamVR beta 2.19.5
- NVIDIA GPU
- Steam Frame, Quest 3/3S/2, or any other headset that supports Steam Link and HEVC decoding

**qaLink Client (Steam Frame only):** Requires SteamOS beta 0.5.11, developer mode enabled and a password set for your user. It lets you switch to H.264, see Frame decode time, and control qaLink directly from the headset

## Install

**PC**

1. Download the [latest release](https://github.com/jamess4rt/qaLink/releases/latest) and unzip it somewhere permanent, such as `C:\qaLink`
2. Run `qalink.exe` and click **Install** in the Overview section
3. Connect your headset through Steam Link and enjoy!

**qaLink Client**

1. Open Konsole on your Frame and run:

   ```bash
   curl -fsSL https://github.com/jamess4rt/qaLink/releases/latest/download/client.sh | bash
   ```

2. Click the qaLink icon in your dashboard, then enter the pairing code in the qaLink Client section on your PC and click **Pair**
3. Enjoy! You can now try H.264 for lower latency and reduced performance overhead

<ins>**Uninstall:**</ins> On PC, click **Uninstall** in the Overview section. On Frame, run:

```bash
sudo /etc/qalink-client/qalink-client uninstall
```

---

Third-party license notices are included in `THIRD_PARTY_NOTICES.txt` in the release archive

AI was used as a tool for research, unattended testing, debugging, learning and workflow automation. It helped speed up parts of development, but qaLink still represents over 300 hours of active solo dev since the beginning of November
