The headsets I've used over the years, from the Vive Pro to the Steam Frame I use today.

I run [Object Tracking](/Object%20Tracking/) on my PC to bring props like [my aerial hoop](#aerial-hoop) into VRChat and line up the virtual space with my physical room. It feels more immersive when I can reach for something in VR and it's there in my room too.

<style>
.view .tundra-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.25rem;
  margin-block: 1.5rem;
}
.view .tundra-gallery img { aspect-ratio: 5 / 4; object-fit: contain; }
.view :is(.tundra-gallery, .hoop-setup) figure > a { display: block; }
.view :is(.tundra-gallery, .hoop-setup) figcaption {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 2.75rem;
  margin-top: .5rem;
  gap: .375rem;
}
.view .signal figcaption a {
  display: inline-grid;
  place-items: center;
  min-height: 2.75rem;
  text-decoration: underline;
}
.view .signal figcaption a[download] { width: 19ch; }
.view .tundra-gallery .mount-download {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
}
.view .mount-download a[download] { grid-column: 2; }
.view .signal .mount-source { justify-self: start; color: var(--site-quiet); }
.view .signal .mount-source:is(:hover, :focus-visible) { color: white; }
@media screen and (hover: hover) and (pointer: fine) and (not (any-pointer: coarse)) {
  .view .tundra-gallery figure:not(:hover):not(:focus-within) .mount-source {
    opacity: 0;
    pointer-events: none;
  }
}
.view .hoop-setup {
  display: grid;
  grid-template-columns: 1fr 1fr 1.1fr;
  gap: 1.5rem;
  align-items: center;
  margin-block: 1rem 2rem;
}
.view .hoop-copy { grid-column: 1 / 3; color: #dedede; }
.view .hoop-photo { grid-area: 1 / 3 / 3 / 4; }
.view .hoop-copy a { text-decoration: underline; }
@media (max-width: 46rem) {
  .view .hoop-setup { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.25rem .75rem; }
  .view .hoop-photo { grid-area: auto / 1 / auto / 3; width: min(100%, 20rem); justify-self: center; }
}
@media (max-width: 40rem) {
  .view .tundra-gallery { grid-template-columns: 1fr; }
  .view .tundra-gallery img { max-height: 15rem; }
}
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

### Unicorn setup

I'm back in unicorn mode. A Tundra Tracker sits on top of my Steam Frame so I can line up the headset's tracking space with Lighthouse.

The mount I printed replaces the Tundra's base plate and screws straight into the tracker. My Babble camera still attaches underneath.

I want to charge the Tundra without running another cable to my headset. I designed a small PCB that fits inside the base and taps into the USB power line between the Frame and my Babble camera. The tracker can only charge this way when both are plugged in. I've ordered the first boards and still need to test them.

<div class="tundra-gallery wide-media">
  <figure class="signal">
    <a href="tundra-assembly.webp"><img src="tundra-assembly.webp" alt="Exploded view of the printed cover, the board and the Tundra Tracker." width="1960" height="1620" loading="lazy"></a>
    <figcaption class="mount-download">
      <a href="tundra-mount-v3.stl" download>Download V3 STL</a>
      <a class="mount-source" href="mount-source.txt" aria-label="Mount source and licence" title="Mount source and licence">Source</a>
    </figcaption>
  </figure>
  <figure class="signal">
    <a href="tundra-charging-board.webp"><img src="tundra-charging-board.webp" alt="The component side of the Tundra PCB with two USB-C sockets and a ribbon cable connector between them." width="1432" height="1120" loading="lazy"></a>
    <figcaption>My first PCB for charging the Tundra</figcaption>
  </figure>
</div>

### Software

I switched from FrameMover back to [OVR Advanced Settings](https://github.com/OpenVR-Advanced-Settings/OpenVR-AdvancedSettings) for playspace movement after its Steam Frame update.

- **Steam Frame**
  - SteamOS and SteamVR
  - Steam Link receives the PC VR stream.
  - [Babble Frame Runtime](https://github.com/Project-Babble/Babble-Frame-Runtime) reads the eyes and the wired mouth camera.
- **PC**
  - Steam and SteamVR handle the PC side of the stream.
  - VRChat receives the eye and mouth tracking over native OSC.
  - I use [OpenHouse](https://github.com/YusufOzmen01/openhouse) for Lighthouse tracking in SteamVR.
  - [CalciumTray](https://github.com/Hackebein/CalciumTray), my fork of [Calcium](https://github.com/PiMaker/Calcium), keeps the Frame and my Lighthouse gear aligned using the headset-mounted Tundra Tracker.
- **Trackers and dongles**
  - My two <a href="https://www.aliexpress.com/item/1005004673179004.html" rel="nofollow noreferrer">Holyiot 21017 USB dongles</a> give me 20 pairing slots for my VIVE Trackers (2.0 and 3.0) and Tundra Trackers.
  - I run [Borealis](https://github.com/Nyabsi/Borealis) with the [Aurora](https://github.com/Nyabsi/Aurora) FPGA patch on my VIVE Tracker 3.0s and Tundras.

### Rating

| Area | Stars out of 5 |
| --- | --- |
| Picture and lenses | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |
| Comfort | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |
| Tracking and controllers | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★★</strong></span> 5/5 |
| Eye and face tracking | <span class="vr-rating-stars" aria-hidden="true"><strong>★★★★</strong>☆</span> 4/5 |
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

## Aerial hoop

<div class="hoop-setup wide-media">
<div class="hoop-copy">

When I give my hoop a spin and let go, it keeps spinning in VRChat too. [Object Tracking](/Object%20Tracking/#2023-the-aerial-hoop) gets the hoop's position and rotation from the Tundra Tracker at the top.

I designed both clips to fit the 34 mm tubing on my X-Pole Sport hoop. The VIVE Tracker uses its ¼″ screw mount. For the Tundra, I reuse the two base plate screws.

</div>
<figure class="signal hoop-photo">
  <a href="hoop-tracker.jpg"><img src="hoop-tracker.jpg" alt="My Tundra Tracker clipped to the black hoop just below the suspension point with a blue printed mount." width="3472" height="4624" loading="lazy"></a>
</figure>
<figure class="signal">
  <a href="hoop-tundra.webp"><img src="hoop-tundra.webp" alt="Blue hoop clip for the Tundra Tracker's two base plate screws." width="1728" height="1440" loading="lazy"></a>
  <figcaption><a href="x-pole-hoop-tundra.stl" download>Download Tundra STL</a></figcaption>
</figure>
<figure class="signal">
  <a href="hoop-vive.webp"><img src="hoop-vive.webp" alt="Blue hoop clip for the VIVE Tracker's ¼″ screw mount." width="1728" height="1440" loading="lazy"></a>
  <figcaption><a href="x-pole-hoop-vive.stl" download>Download VIVE STL</a></figcaption>
</figure>
</div>
