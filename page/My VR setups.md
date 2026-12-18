The headsets I've used over the years, from the Vive Pro to the Steam Frame I use today.

I run [Object Tracking](/Object%20Tracking/) on my PC to bring my props into VRChat and line up the virtual space with my physical room. It feels more immersive when I can reach for something in VR and it's there in my room too.

<style>
.vr-rating-stars {
  color: var(--site-quiet, #939393);
  letter-spacing: .08em;
  margin-inline-end: .4em;
}
.vr-rating-stars strong { color: #ffd166; }
.view table:has(.vr-rating-stars) td:last-child {
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
</style>

## Steam Frame

I stream VRChat from my PC to the Frame and use the [Arcturus Vision Camera](https://arcturus.vision/) for stereo color passthrough. My Babble mouth tracker plugs into a Seminer splitter with a 60 cm USB-C cable. The Frame takes the wired MIPI camera feed over USB and handles the mouth tracking. <a href="https://www.amazon.de/dp/B0DCBNGXKG" rel="nofollow noreferrer">USB-C splitter I use</a>

The eye and face tracking are more than good enough for me in VRChat.

I'm also building a [PCIe USB hub for the Steam Frame](/Steam%20Frame%20PCIe%20USB%20hub/).

### Unicorn setup

I'm back in unicorn mode. A Tundra Tracker sits above the Arcturus camera and moves with the headset, giving me a Lighthouse reference to line up the two tracking spaces.

I printed a mount that doubles as the Tundra's bottom cover and fits its two existing screw holes. It keeps the Babble camera mount underneath. I started from [Nadzyomo's Steam Frame mount](https://www.printables.com/model/1855280-steam-frame-ft-mount-w-arcturus-vision).

I'm designing a PCB to fit under that cover. The idea is to charge the Tundra from the Frame's USB connection while passing power and data through to the Babble camera. The mount is on my headset. The board is still in development.

### Software

I switched from FrameMover back to [OVR Advanced Settings](https://github.com/OpenVR-Advanced-Settings/OpenVR-AdvancedSettings) for playspace movement after its Steam Frame update.

- **Steam Frame**
  - SteamOS and SteamVR
  - Steam Link receives the PC VR stream.
  - [Babble Frame Runtime](https://github.com/Project-Babble/Babble-Frame-Runtime) reads the eyes and the wired mouth camera.
- **PC**
  - Steam and SteamVR handle the PC side of the stream.
  - VRChat receives the eye and mouth tracking over native OSC.
  - [openhouse](https://github.com/YusufOzmen01/openhouse) drives my Lighthouse gear.
  - [CalciumTray](https://github.com/Hackebein/CalciumTray), my fork of [Calcium](https://github.com/PiMaker/Calcium), keeps the Frame and my Lighthouse gear aligned using the headset-mounted Tundra Tracker.

### Rating

| Area | Stars out of 5 |
| --- | --- |
| Picture and lenses | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |
| Comfort | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |
| Tracking and controllers | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★★</strong></span> 5/5 |
| Eye and face tracking | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★★</strong></span> 5/5 |
| Audio and microphone | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |
| PC connection | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★★</strong></span> 5/5 |
| Ease of setup | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |

### Notes

#### QuestLHSync drift

Before the Tundra mount, I tried [QuestLHSync](https://github.com/CreoleVR/QuestLHSync) to line up my Lighthouse trackers with the Frame. People suggested trying both stable and beta and said the headset cameras might pick up the base stations differently. I still saw regular drift on both versions. With that setup, I rated tracking and controllers 3/5.

#### Ergonomic accessories

The [Steam Frame Ergonomic Accessories Kit](https://store.steampowered.com/app/4978440/Steam_Frame_Ergonomic_Accessories_Kit/) was out of stock, so I've been using the Frame without the top strap or the controller hand straps. I've already had a controller fly out of my hand and across the room twice.

#### Packet loss on 6 GHz

I had my router's 6 GHz band on a separate network from 2.4 and 5 GHz. With that setup I saw more than 60% packet loss on the Frame. I ran into trouble with the separate 6 GHz adapter too, while my Vive setup behaved normally. I could hear my friends' voices echo. I suspect the echo was related to the packet loss, but I haven't pinned down the cause.

#### When eye tracking froze

I've had eye tracking freeze while my mouth still moved. SteamVR's log on the Frame, `~/.steam/steam/logs/eyetracking.txt`, showed `Failed to upload weights to cDSP: 1`.

The last time I logged it was 14 November 2026, on SteamOS 0.4.5, SteamVR 2.18.2 and Babble Frame Runtime 1.3.

#### Getting OSC to run on the Frame

I started this because I couldn't get OSC to start in standalone VRChat. Once I had a workaround, I wanted to see if I could get my eyes moving too. I put together a small add-on that sent gaze and blinking to VRChat and started with the game. It all ran on the headset.

Valve later [re-enabled Android Network Service Discovery in Lepton 3.0.9](https://gitlab.steamos.cloud/frame-public/lepton/-/commit/d6dab9b), which let VRChat start OSC again. Project Babble was also releasing its own [Frame Runtime](https://github.com/Project-Babble/Babble-Frame-Runtime/releases). I left my [standalone experiment](https://github.com/Hackebein/Steam-Frame-VRChat-Standalone-Eyetracking) online as an archive. These days I usually stream VRChat from my PC, as in the setup above.

## Quest 3

For my unicorn setup, I mounted a tracker on the top left of the Quest 3 to line it up with my Lighthouse trackers. I used [Valve Index controllers](https://store.steampowered.com/app/1059550/Valve_Index_Controllers/) with it.

I rooted my Quest 3 to turn off the proximity sensor that detects when I'm wearing it.

### Software

- **Quest 3**
  - [Virtual Desktop](https://www.vrdesktop.net/)
- **PC**
  - Virtual Desktop Streamer
  - SteamVR
  - [OVR Advanced Settings](https://github.com/OpenVR-Advanced-Settings/OpenVR-AdvancedSettings) for playspace movement

### Rating

| Area | Stars out of 5 |
| --- | --- |
| Picture and lenses | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |
| Comfort | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |
| Tracking and controllers | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |
| Eye and face tracking | <span class="vr-rating-stars" aria-hidden="true">☆☆☆☆☆</span> 0/5 |
| Audio and microphone | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |
| PC connection | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |
| Ease of setup | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |

### Notes

I left eye and face tracking unfinished on the Quest 3. Between the USB ports I needed and getting power to the headset and accessories, I never found a setup I was happy with.

I had to reset the Quest 3 several times to get it working again, even though my settings hadn't changed.

Early on, I could switch to passthrough and the Quest 3 would keep sending tracking data and playing audio. That stopped working for me after a Meta update. I still miss being able to do that.

## Vive Pro Eye

I had two Vive Pro Eye setups. Both had a mounted face tracker, [Valve Index controllers](https://store.steampowered.com/app/1059550/Valve_Index_Controllers/) and an [Antlion Audio ModMic](https://antlionaudio.com/collections/microphones).

### Software

- **PC**
  - SteamVR
  - [VIVE Wireless](https://www.vive.com/us/support/wireless-adapter/category_howto/about-vive-wireless.html)
  - [SRanipal](https://developer.vive.com/us/hardware/facial-tracker/) for eye and face tracking
  - OVR Advanced Settings

### Rating

| Area | Stars out of 5 |
| --- | --- |
| Picture and lenses | <span class="vr-rating-stars" aria-hidden="true"><strong>★★</strong>☆☆☆</span> 2/5 |
| Comfort | <span class="vr-rating-stars" aria-hidden="true"><strong>★★</strong>☆☆☆</span> 2/5 |
| Tracking and controllers | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★★</strong></span> 5/5 |
| Eye and face tracking | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |
| Audio and microphone | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |
| PC connection | <span class="vr-rating-stars" aria-hidden="true"><strong>★</strong>☆☆☆☆</span> 1/5 |
| Ease of setup | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |

## Vive Pro

I used [Valve Index controllers](https://store.steampowered.com/app/1059550/Valve_Index_Controllers/), a ModMic and a mounted face tracker on the Vive Pro as well.

### Software

- **PC**
  - SteamVR
  - VIVE Wireless
  - SRanipal for face tracking only
  - OVR Advanced Settings

### Rating

| Area | Stars out of 5 |
| --- | --- |
| Picture and lenses | <span class="vr-rating-stars" aria-hidden="true"><strong>★★</strong>☆☆☆</span> 2/5 |
| Comfort | <span class="vr-rating-stars" aria-hidden="true"><strong>★★</strong>☆☆☆</span> 2/5 |
| Tracking and controllers | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★★</strong></span> 5/5 |
| Eye and face tracking | <span class="vr-rating-stars" aria-hidden="true"><strong>★★</strong>☆☆☆</span> 2/5 |
| Audio and microphone | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |
| PC connection | <span class="vr-rating-stars" aria-hidden="true"><strong>★</strong>☆☆☆☆</span> 1/5 |
| Ease of setup | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★</strong>☆☆</span> 3/5 |

## For experiments

### Quest Pro

I got the Quest Pro for eye tracking. The better picture on the Quest 3 mattered more to me day to day, so I kept the Quest Pro for experiments.

### Bigscreen Beyond

The face scan got my IPD wrong, so the Bigscreen Beyond's lenses didn't line up for me.

<h3 id="steam-index">Steam Index</h3>

I bought this headset ahead of nofio. After trying the Bigscreen Beyond, I spent about ten hours using this one. The view through the lenses looked low-res to me, and I kept running into technical issues.

I didn't know my actual IPD at the time. The lenses couldn't move quite as far apart as they could on my other headsets, so this was the hardest one to line up with my eyes. The parts I'd bought for DIY eye and face tracking stayed unused.
