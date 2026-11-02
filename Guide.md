This guide follows the compact **GITC Uplift** tab, introduced after the v1.7.0 release. The screenshots show the layout in build `1.7.0+86c4117`. If your Setup section has a stage dropdown instead of the diagram below, you have an earlier layout.

## Opening the tab

Press **Home** in the game to open ReShade, or use the overlay key you configured. Select **GITC Uplift** and tick **Enable**. Check the status card before adjusting the look.

## The whole tab

The tab follows the order in which you set up a shot. Check the status card, choose a stage in **Setup**, then adjust **Look**. On a narrow overlay the paired panels stack vertically. The same controls remain available.

<details>
<summary>Show the numbered map of the whole tab</summary>

![Map of the GITC Uplift tab from Enable to Restore all defaults](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/overview.png)

1. **GITC Uplift.** Open ReShade with **Home** (or your configured overlay key), then select this tab.
2. **Enable, Hotkey and Language.** Tick **Enable** to run NR. Click the hotkey button and press a key to bind it. Right-click to clear it. The language menu is on the right.
3. **Status card.** Check whether NR is working, where it ran and which inputs it received.
4. **Setup.** Choose the stage, motion vectors, pass count, network and working resolution.
5. **Look and Passes.** Adjust the image and character controls. When the count is two or more, expand a later pass beneath Look to edit it.
6. **More sections.** Expand Result shaping, Mask and HUD, Fixes, Advanced or Details. **Restore all defaults** at the foot of the tab asks for confirmation and preserves the Enable switch.

</details>

## The card

Use the card to confirm what actually ran. A selected stage or network in Setup is a preference. The card and the recorded-pass table in Details describe the last work Uplift observed.

![Working status card with recorded placement, motion, resolution and an explanation](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/card.png)

1. **NR is working.** Uplift has recorded NR work. Read the title and values even if your ReShade theme uses different colours.
2. **Running at and Motion vectors.** This session actually ran **On Present**, with motion shown as **none**. A split chain can list more than one stage.
3. **Backend and Resolution.** This Direct3D 11 game uses a Direct3D 12 bridge. NR worked at the full 2180 × 1400 in this capture.
4. **Why and the footer.** Here the game has yet to supply DLSS vectors. The footer shows that both requested passes ran and gives the reported VRAM use.

![Status card with NR switched off and the Turn on button](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/card-off.png)

1. **NR is off.** The reason appears under the title. In this case, neural rendering is switched off.
2. **Turn on.** Click the button, tick **Enable**, or press your bound hotkey to start NR.

### Safety latches

A failed graphics operation can leave a saved safety lock. If an option you previously used is unavailable, check the red banner before changing your preset.

![Red safety latch identifying blocked DLSS stages and the next-launch recovery action](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/safety-latch.png)

1. **SAFETY LATCH ACTIVE.** A safety lock is blocking a feature. The banner stays above the status card while the lock applies.
2. **Affected feature and reason.** This example names **Pre-DLSS and After DLSS** and reports a previous device removal. A native Vulkan lock names the affected Vulkan feature instead.
3. **Clear latch for next launch.** Use this action to clear the saved lock, then restart the game to retry the feature. If the banner offers **Retry now**, that particular retry is available in the current session.

## Setup

Choose where neural rendering (NR) runs, how many passes to use and the image size each stage processes.

![Stage picker and Setup controls for a two-pass chain from Pre-DLSS to Before Framegen](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/setup.png)

1. **NR stage.** Click a stage to place pass 1. The badges show where passes ran. Here **P1** ran at **Pre-DLSS** and **P2** ran at **Before Framegen**, after game post-processing and the HUD.
2. **Motion vectors.** Select **DLSS** to use motion vectors supplied by the game. Select **Off** to run NR without motion vectors.
3. **Native mask blend mode.** Choose how the NR runtime blends its native mask. NR 310.8 greys out this control. The separate ReShade mask has its own setting under **Mask and HUD**.
4. **Pass count.** Set the count to **2** and release the slider. Open **Pass 2** below Look to choose its stage, network and look.
5. **Network preset.** Choose the network for pass 1. This example uses **B: Small FP8**. Later passes can select their own network.
6. **Working resolution.** **Full** uses the image size at the selected stage. Here Pre-DLSS works at **1280 × 720** while the display is **1920 × 1080**. Choose **Custom** to set a percentage.

### Choosing an NR stage

| Stage | Image the pass receives |
|---|---|
| **Pre-DLSS** | The render-resolution input to the eligible DLSS upscaling or Ray Reconstruction operation. The game still has to upscale or reconstruct this frame. |
| **After DLSS** | The upscaled DLSS output, before the game finishes its remaining post-processing and HUD. |
| **Before Framegen** | The finished real frame at a verified game-facing Streamline Present, after game post-processing and before frame generation. |
| **On Present** | The frame at ReShade’s Present placement. When ReShade is downstream of FG, this can include every generated frame. |

Click a rounded stage button to choose the preference for pass 1. The diagram’s game, reconstruction, upscaling, post-processing, frame-generation and display nodes give you context. The **P1**, **P2** or **P1–2** badges and their counts show the recorded groups. If a label is present in the diagram but has no recorded pass, check **Running at** and **Details**.

**Before Framegen** and **On Present** are two placements for the same Present group. All passes assigned to that group use the same placement. With FG off, that group uses ordinary Present. With FG on, Before Framegen requires a verified Streamline handoff on a supported 64-bit DX12 or Vulkan route. DLSS upscaling is optional for this placement. If Uplift reports **Before FG unavailable**, read the stated reason. An explicit Before Framegen selection does not silently run those passes at After DLSS or On Present.

### Working resolution

![Custom NR working resolution at 50 percent with measured pixel dimensions and upsampling options](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/custom-resolution.png)

1. **Working resolution.** Choose **Custom** to reveal the percentage slider. **Quality**, **Balanced** and **Performance** are fixed scales. **Match game** follows the game’s DLSS render size when available.
2. **Custom scale.** Drag to preview the target, then release to apply it. Ctrl-click to type an exact percentage between 25 and 100.
3. **NR working size.** At **50%**, this 2180 × 1400 image is processed at **1090 × 700**. Compare the working size with **Output** when checking cost or softness.
4. **Upsampling.** Choose how the NR change returns to the full-size image. **Edge-aware** respects edges. **Classic** uses bilinear upsampling and is slightly cheaper. This row appears when a pass group needs upsampling.

The model has a minimum working canvas with a 640 px long side and a 360 px short side. The actual NR dimensions can therefore differ from a simple percentage calculation. Use the pixel readout when comparing resolutions. **Reset** beside a changed section title restores that section. The small **‹** beside a changed setting restores just that row.

### Motion sources and effect order

- **DLSS** uses the vectors supplied to the game’s DLSS operation. At a Present stage, Uplift uses an eligible copy when it has one. Check the card or **Motion used** in Details to see what the pass received.
- **Launchpad** and **Lumenite** use ReShade effects. Enable the provider’s technique on ReShade’s Home tab, enable **Uplift (DLSS-NR position)** from `Uplift.fx`, and put it **below** the provider. In the shader settings, leave **Allow Launchpad motion** or **Allow Lumenite motion** ticked for the source you want. Both permissions default on where supported. Lumenite requires Direct3D 10 or newer on the Direct3D path.
- **Off** runs NR without vectors. It also works in games without a DLSS upscaler.

If ReShade runs downstream of FG, its optical-flow effects may be too late for **Before Framegen**. Open **Advanced → Routing → Motion when ReShade runs after FG** and explicitly choose **DLSS** when vectors are available, or **Off**. Your ordinary Present motion choice is retained.

### Greyed options

![Disabled Direct3D 9Ex option in a Direct3D 11 session, with the reason below it](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/greyed-option.png)

1. **Unavailable option.** This Direct3D 11 session greys out **Use Direct3D 9Ex**.
2. **Reason.** The line underneath explains that the option is only for Direct3D 9 games. Hover over a greyed option elsewhere in the tab to see its reason.

## Look

Start with **Mine**. Adjust style, strength and detail in **Image**, then use **Characters** to control how skin and faces respond.

![Look with Mine selected, Style B, inherited skin structure and Keep faces enabled](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/look.png)

1. **Compare.** Select **Built-in** to preview the default look read-only. Select **Mine** to return to your settings.
2. **Style and Intensity.** **Style A**, **B** and **C** choose the processing style. **Intensity** controls how much NR changes the image. Its regular slider runs from 0 to 1. **Network preset** is a separate choice in Setup.
3. **Structure and Local tone.** Structure controls the fine detail NR adds. Local tone controls its local contrast.
4. **Character mask.** Enable NR’s own character mask to protect characters.
5. **Skin follows Structure.** When ticked, **Skin structure** follows the Structure slider. Untick it to set a separate value for skin.
6. **Keep faces.** Keep NR lighting and shading while protecting facial detail. **Face protection** at 0 preserves the game’s fine facial structure. At 1, NR’s fine structure passes through. A higher **Lighting scale (% of height)** keeps only broader changes as lighting.

### Keep faces

**Keep faces** costs an extra NR evaluation per protected stage and needs additional video memory. It first protects the stage used by pass 1. When a later group also needs protection, enable **Keep faces here** in that group’s first pass. For specks, holes or glowing outlines, use the face-mask preview in Advanced. [Tuning Keep faces](#tuning-keep-faces)

### Passes at different stages

Choose the pass count under **Setup → Frame inputs → Passes**. The additional pass editors open **under Look**. Each extra pass processes the result of the preceding pass and adds another NR evaluation at its working size.

![Pass 2 editor with Before Framegen placement, its own stage resolution and independent look](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/split-stage-pass.png)

1. **Pass header.** Expand **Pass 2**. Its header shows the stage and whether it has its own look.
2. **Runs at.** **Same as pass 1** keeps pass 2 with pass 1. Here **Before Framegen** runs it later, on the finished real frame. A pass can use the same stage as the preceding pass or a later one.
3. **Network preset.** Inherit pass 1’s network or choose a network for this pass. This works independently of the look checkbox.
4. **Stage settings.** The first pass of a later stage group can set that group’s resolution. With **Keep faces** enabled, **Keep faces here** adds face protection at this stage for an extra NR evaluation.
5. **Same look as pass 1.** Tick to inherit pass 1’s look. Untick to reveal this pass’s controls.
6. **Pass look.** Here pass 2 uses **Style A** while pass 1 uses **Style B**. This editor also has its own intensity, tone, structure, skin, character mask, transfer strength and colour strength.

For example, choose **After DLSS** for pass 1, set **Pass count** to 2, then select **Before Framegen** under **Pass 2 → Runs at**. On a supported route with FG active, the first pass processes the DLSS output and the second processes the finished real frame before interpolation. Confirm both rows in **Details**.

The available choices depend on the API, backend, DLSS inputs and presentation order. Split-stage processing is available on eligible DX12 and DX11 DLSS routes and on supported native Vulkan DLSS routes. A fixed one-stage route greys out **Runs at**. When Uplift reports a temporary stage or motion change, the card explains why.

## Result shaping

![Result shaping](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/result-shaping.png)

1. **Shape result**: reshapes NR's result live. Off leaves NR's output exactly as it is. The rows below appear when it's on.
2. **Edit strength**: 0 removes NR's change, 1 keeps it, 2 doubles it.
3. **Brightening** and **Darkening**: how much of NR's brightening and darkening is kept.
4. **Colour** and **Hue shift**: how far NR changes saturation and hues. 0 keeps the game's.
5. **Shadows**, **Midtones** and **Highlights**: scale NR's change in the dark, middle and bright parts of the image.
6. **Max brightening**, **Max darkening** and **Max colour change**: soft caps on how far a pixel can change. 0 is no cap.
7. **Large-scale tone** and **Fine detail**: scale NR's broad lighting change and its small-scale change.
8. **Detail radius**: where broad change ends and fine detail begins.
9. **Halo suppression**: reduces the dark rings NR leaves next to bright objects.
10. **Stabilise**: smooths NR's broad change over time. **Static** suits still views, **Motion** moving ones.
11. **Stabilise time** and **Stabilise detail**: longer is steadier but slower to follow lighting; detail smooths the small-scale
    change too. They appear when Stabilise isn't Off.

## Mask and HUD

![Mask and HUD](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/mask-and-hud.png)

1. **NR mask**: with **Auto**, an effect can limit where NR works. `UpliftMask.fx` is an example. **Off** ignores it. The grey line
   below says what the mask is doing now.
2. **UI correction**: NR's own HUD protection. After DLSS it isn't needed (the HUD is drawn after NR); at Present, use the NR mask
   instead. The grey line below says whether it's needed here.

## Fixes

Only change these if you know what you are doing.

![Fixes](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/fixes.png)

1. **Encoding**: how the image is encoded. Auto follows the game.
2. **Diffuse white (nits)**: the brightness NR treats as paper white. Untick **Automatic diffuse white** to set it yourself.
3. **Transfer strength** and **Colour strength**: how much of NR's brightness and colour change reaches the image.
4. **Input exposure**: where NR's input brightness comes from in HDR games. A broken game exposure always falls back to the meter.
5. **Auto exposure** and **Blend (game to meter)**: only with Auto. **Blend** mixes the game's exposure and Uplift's meter (lower looks more like the
   game, higher is more even between scenes); **Switch** uses the game's own.
6. **Adaptation** and its two rates: only with Auto or Metered. How fast the meter follows brighter and darker scenes.
7. **Linear unit (nits)**: the nits of 1.0 in a linear or scRGB image. 0 is automatic.
8. **Primaries**: the image's colour primaries. Auto suits almost every game.
9. **Neural transfer**: how NR's change returns to HDR.
10. **Chroma clamp (stops)**: keeps each colour's change close to the brightness change. 0 is off.
11. **Near-black colour guard**: stops noise near black from turning into green or grey specks.
12. **Motion scale X** and **Y**: multiply the motion NR is given. A negative value flips the axis.
13. **Chained history**: off resets passes 2 and later every frame (for testing).
14. **Game state after NR**: what Uplift restores after NR runs inside the game's frame. Greyed when NR can't run there.

## Advanced

![Advanced](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/advanced.png)

1. **Present with frame generation**: lets NR at Present run while frame generation is on: on every frame, at twice the cost or more.
2. **Grace (seconds)**: how long NR keeps its memory after you switch it off, so a quick toggle doesn't reload it.
3. **VRAM margin**: video memory NR always leaves free for the game. 0 is automatic (512 MiB).
4. **Video memory check**: **Careful** leaves the game its budget and pauses NR when the game needs the memory back. **Relaxed** lets NR
   go about 1 GB past the game's budget; **Off** never checks, like other DLSS-NR add-ons. Both can stutter in games that really use all
   their video memory.
5. **Resume when VRAM frees up**: after NR paused because the game needed video memory.
6. **Show the NVIDIA indicator**: NVIDIA's on-screen NR indicator, from the next load.
7. **Show the face mask**: greyed until you tick **Keep faces** (Look); then the Keep faces tuning rows appear below it. See
   [Tuning Keep faces](#tuning-keep-faces).
8. **Log level**: how much Uplift writes to `ReShade.log`.
9. **Runtime path**: where `nvngx_dlssnr.dll` is. Empty looks in the `GITC-Uplift` folder next to the add-on, then next to the add-on, then next to the game. From the next game start.
10. **NGX hooks**: **Off** is safe mode: nothing is hooked, and NR runs at Present only. From the next game start.
11. **When another NR producer runs**: **Yield** stands down while another NR tool runs in the game; **Observe** keeps going.
12. **Vulkan NR at Present**: 64-bit Vulkan games only. **Native** runs NR on the game's own Vulkan device; **Direct3D 12** on a private
    DX12 device; **Helper** in Uplift's helper process. Each falls back to the next by itself, and **Details** says where NR runs and why.
    Native from the next game start. Only **Native** runs NR inside the game's DLSS: picking Direct3D 12 or Helper moves the NR stage to Present,
    and After DLSS and Before upscaling are greyed out. If native NR fails only at Present, After DLSS and Before upscaling stay available.
13. **Retry automatically after a failure**: retries after 1, 2, 4, 8, 16 and 30 seconds, then waits for you.
14. **Use Direct3D 9Ex**: Direct3D 9 games only (greyed elsewhere). Much faster; restart the game. If the game then won't start,
    start it again: Uplift turns this off by itself.

### Tuning Keep faces

These rows are in Advanced. **Show the face mask** is greyed and the others are hidden until you tick **Keep faces** (Look). You don't
need them most of the time.

Tuning is really simple:
1) Tick **Show the face mask**. Magenta should cover skin only.
2) Specks on glints or sparkles: raise **Remove specks**, or raise **Mask threshold**.
3) Glowing spots on characters: raise **Lighting density**.
4) Holes in shadowed skin: keep **Fill skin by colour** on, then raise **Colour tolerance** or **Fill radius**.
5) Clothes or hair turning magenta: lower **Colour tolerance**, or turn **Fill skin by colour** off. If it isn't the fill, raise
   **Full protection at**.
6) Untick **Show the face mask** to see the result.

Done!

![Tuning Keep faces](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/keep-faces-tuning.png)

The rows:

1. **Show the face mask**: tints what Keep faces protects in magenta, so you can see what it finds.
2. **Mask threshold (% of brightness)**: how small a change still counts as noise. Raise it if the mask speckles the background or
   bright glints; lower it if faces are only faintly tinted.
3. **Full protection at (% of brightness)**: from this change on, a pixel counts fully as face. Lower it if faces are tinted only in
   patches; raise it if hair or clothes are tinted too.
4. **Mask strength**: raise it if the mask has holes inside faces; lower it if it spreads past them.
5. **Mask softness (% of height)**: raise it if the mask looks blotchy or flickers; lower it if it spreads past faces.
6. **Edge falloff (% of height)**: lower it if light glows past a character's outline; raise it if outlines show a dark rim.
7. **Lighting density**: raise it if glints or bright edges leave glowing spots on characters; lower it if the lighting fades near the
   edges of faces.
8. **Fill skin by colour**: grows the mask over nearby skin of the same colour, such as skin in shadow. Turn it off if clothes or hair
   of a skin-like colour turn magenta.
9. **Fill radius (% of height)**: how far the fill reaches. Raise it if broad patches of skin are still uncovered; lower it if the fill
   spreads onto nearby surfaces.
10. **Colour tolerance**: how close to the skin colour a pixel must be to be filled. Raise it if skin in shadow is still uncovered;
    lower it if clothes or hair turn magenta.
11. **Remove specks (px)**: bright specks up to about this size (glints, sparkles) keep NR's normal result. Larger sizes also stop
    protecting tiny face details, such as a far-away eye. 0 turns it off.

## Details

![Details](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/details.png)

1. **Details**: everything Uplift knows right now, one line each: its state, where NR runs, the motion vectors, the size it works
   at, frame generation and video memory. Include these lines when you report a problem.
2. **Restore all defaults**: every setting back to its default. It asks once first.

## The card's messages

- **"NR is off"**: tick **Enable**, or press **Turn on**.
- **"The NR runtime was not found"**: put `nvngx_dlssnr.dll` into the `GITC-Uplift` folder next to the add-ons and restart the game.
- **"Move nvngx_dlssnr.dll"**: it's next to the game's .exe, where NVIDIA's DLSS loads it first (RTX 50 cards). Move it into the `GITC-Uplift` folder next to the add-ons and restart the game.
- **"NR failed"**, with an NVIDIA error code: your `nvngx_dlssnr.dll` doesn't work with your card, or your driver is out of date.
- **"NR needs at least 640x360"**: raise the game's resolution or window size.
- **"Another NR tool is running"**: remove the other DLSS5 add-on and restart the game.
- **"Keep faces paused"**: not enough video memory for its extra NR run. NR keeps going without it, and Keep faces comes back by itself
  when there is room. Lower **Resolution** or **Pass count** to make room.
- **"Keep faces stopped"**: its extra NR run failed, and NR keeps going without it. Untick and tick **Keep faces** to try again.

More in the README: [If something's wrong](https://github.com/ghostinthecamera/GITC-Uplift#if-somethings-wrong).

[Back to the README](https://github.com/ghostinthecamera/GITC-Uplift#readme)
