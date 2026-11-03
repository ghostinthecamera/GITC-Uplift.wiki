This guide covers **GITC Uplift v1.8.0** and its compact tab. The screenshots were captured from preview build `1.7.0+86c4117`, which introduced this layout. If your Setup section has a stage dropdown instead of the diagram below, you have an earlier layout.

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

**Before Framegen** and **On Present** are two placements for the same Present group. All passes assigned to that group use the same placement. With FG on, Before Framegen requires a verified Streamline handoff on a supported 64-bit DX12 or Vulkan route. DLSS upscaling is optional for this placement. If Uplift reports **Before FG unavailable**, read the stated reason. An explicit Before Framegen selection does not silently run those passes at After DLSS or On Present.

### Turning frame generation on after selecting On Present

With FG off, clicking **On Present** in the stage picker selects ordinary Present immediately. Your choice under **Advanced → Routing → Present with frame generation** stays saved. When you turn FG on, Uplift applies that saved mode without a prompt.

- **Off** keeps NR at Present disabled while FG is active.
- **Before Framegen** runs the Present passes on the finished real frame before Streamline generates frames, on a supported route.
- **On Present** runs the passes at ReShade Present, including generated frames if ReShade receives them.

For example, if you saved **Before Framegen**, you can select **On Present** while FG is off and turn FG back on. The passes return to **Before Framegen** automatically. The stage picker shows the performance warning only if you then click **On Present** while FG is active and that mode is not already saved.

This stage-picker behaviour applies from build `1.7.0+4e86747`.

### Working resolution

![Custom NR working resolution at 50 percent with measured pixel dimensions and upsampling options](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/custom-resolution.png)

1. **Working resolution.** Choose **Custom** to reveal the percentage slider. **Quality**, **Balanced** and **Performance** are fixed scales. **Match game** follows the game’s DLSS render size when available.
2. **Custom scale.** Drag to preview the target, then release to apply it. Ctrl-click to type an exact percentage between 25 and 100.
3. **NR working size.** At **50%**, this 2180 × 1400 image is processed at **1090 × 700**. Compare the working size with **Output** when checking cost or softness.
4. **Upsampling.** Choose how the NR change returns to the full-size image. **Edge-aware** respects edges. **Classic** uses bilinear upsampling and is slightly cheaper. This row appears when a pass group needs upsampling.

The model has a minimum working canvas with a 640 px long side and a 360 px short side. The actual NR dimensions can therefore differ from a simple percentage calculation. Use the pixel readout when comparing resolutions. **Reset** beside a changed section title restores that section. The small **‹** beside a changed setting restores just that row.

### Motion sources and effect order

- **DLSS** uses the vectors supplied to the game’s DLSS operation. At a Present stage, Uplift uses an eligible copy when it has one. Check the card or **Motion used** in Details to see what the pass received.
- **Launchpad** and **Lumenite** use ReShade effects. Enable **iMMERSE Launchpad** or **Lumenite Kernel** on ReShade’s Home tab, enable **Uplift (DLSS-NR position)** from `Uplift.fx`, and put it **below** the provider. In the shader settings, leave **Allow Launchpad motion** or **Allow Lumenite motion** ticked for the source you want. Both permissions default on where supported. If an older preset explicitly set `UPLIFT_USE_LAUNCHPAD` or `UPLIFT_USE_LUMENITE` to 0, remove that override or set it to 1 and reload the effects. Lumenite requires Direct3D 10 or newer on the Direct3D path.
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
2. **Style and Intensity.** **Style A**, **B** and **C** choose the processing style. **Intensity** controls how much NR changes the image. Its regular slider runs from 0 to 1. Ctrl-click to enter a value. For a stronger image change beyond full NR, raise **Edit strength** under Result shaping. **Network preset** is a separate choice in Setup.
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

Use **Look** to choose the NR result you like first. Open **Result shaping** to change how strongly its edits appear in the final image.

![Result shaping with Shape result enabled and separate strength, colour and tonal-range groups](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/result-shaping.png)

1. **Shape result.** Tick to adjust the final NR change live. In a split chain, shaping applies to the change from the last stage.
2. **Edit strength.** 0 removes that change, 1 keeps it and 2 doubles it. Use this for a stronger result once NR intensity is at 1.
3. **Brightening and Darkening.** Adjust the lightening and darkening parts of the change independently.
4. **Colour and Hue shift.** Adjust changes to saturation and hue. At 0, the corresponding component retains the game’s colour.
5. **Tonal range.** Use **Shadows**, **Midtones** and **Highlights** to weight changes by brightness.

### Limits and stability

![Limits and detail controls with Stabilise set to Off](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/limits-and-stability.png)

1. **Limits.** Cap brightening and darkening in stops, or cap the colour change. A cap of 0 leaves that change unlimited.
2. **Large-scale tone and Fine detail.** Control broad lighting changes separately from small-scale detail. **Detail radius** sets where the two are separated.
3. **Halo suppression.** Increase it to reduce dark rings that NR introduces along bright edges.
4. **Stabilise.** **Static** suits still views and **Motion** suits moving ones. Enabling either reveals the time and detail controls. A longer time smooths fluctuations but reacts more slowly to lighting changes.

## Mask and HUD

Use these controls when an overlay, HUD element or region of the frame should keep the game’s original pixels.

![Mask and HUD controls with the actual mask and UI-correction availability messages](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/mask-and-hud.png)

1. **NR mask.** With **Auto (UPLIFT_MASK)**, an effect can limit NR through the texture’s red channel. 0 keeps the original image, 1 applies the full change, and 0.5 applies half. **Off** ignores this texture. Here no effect writes it.
2. **UI correction.** The runtime’s HUD correction needs a HUD-free image. The message here explains that the HUD is already in this frame. Use the NR mask to protect it. Forcing **On** only forwards the runtime switch.

To try the supplied example, enable `UpliftMask.fx` in ReShade and leave **NR mask** on **Auto (UPLIFT_MASK)**. Move **Split** to compare the original image on the left with NR on the right. **Feather** softens the transition. Uplift reads the previous eligible mask copy. On a Before Framegen route, an active mask that cannot be associated with a real frame can make that placement unavailable. Check the status message before judging the result.

## Fixes

Use **Fixes** when there is a specific colour, exposure or motion problem. Start with the input encoding and exposure source before tuning individual strengths.

![Colour fixes and the Auto exposure controls with Smooth adaptation selected](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/fixes.png)

1. **Encoding and Diffuse white.** Leave **Encoding** on Auto to follow the game. Untick **Automatic diffuse white** to enter a paper-white brightness in nits.
2. **Transfer strength and Colour strength.** Set how much of NR’s brightness change and colour change reach the image.
3. **Input exposure.** On scene-linear input, choose **Auto**, **Game**, **Metered** or **Manual**. Game exposure comes from DLSS. Manual uses diffuse white. Uplift does not meter sRGB, scRGB or HDR10 input.
4. **Auto exposure.** Under **Auto**, **Blend** mixes game exposure and Uplift’s meter. Raise **Blend (game to meter)** for a more even response across scenes. **Switch** uses the game’s exposure while it is usable.
5. **Adaptation.** With Auto or Metered, choose **Smooth** to adjust how quickly the meter follows brighter and darker scenes.

### Colour conversion and motion

![Colour conversion, motion scaling, chained history and game-state restoration](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/fixes-conversion-motion.png)

1. **Linear unit and Primaries.** Linear unit sets the nits represented by 1.0 in a linear or scRGB image. Zero selects automatic. **Primaries** specifies the source gamut, normally **Auto**.
2. **Neural transfer.** Choose how the NR change is transferred back to HDR.
3. **Chroma clamp and Near-black colour guard.** Chroma clamp limits individual colour-channel changes relative to the brightness change. Zero disables the clamp. The near-black guard suppresses coloured specks in deep shadows.
4. **Motion scale X and Y.** Multiply the horizontal or vertical motion supplied to NR. A negative value flips that axis.
5. **Chained history.** Leave this enabled for normal use. Disabling it resets the history of passes 2 and later each frame for testing.
6. **Game state after NR.** Choose how much graphics state Uplift restores after running inside the game’s frame. The control is greyed out when these placements are unavailable.

If the image drifts in the wrong direction, check the selected motion source and **Motion used** in Details before changing either motion scale. If HDR brightness is unexpectedly flat or unstable, check the game’s encoding, diffuse white and input exposure first. Uplift falls back to its meter when the supplied game exposure is unusable.

## Advanced

### Routing, memory and recovery

![Advanced routing, frame generation, Vulkan backends, memory budget and recovery controls](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/advanced.png)

1. **Present with frame generation.** Choose how passes assigned to the shared Present route run when FG is active. **Before Framegen** works on the finished real frame at a verified Streamline handoff. **On Present** works at ReShade Present and can include generated frames. Choose **Off** to prevent NR from processing ReShade Presents while FG is active.
2. **Vulkan NR at Present.** In 64-bit Vulkan games, **Native** uses the game’s Vulkan device. **Direct3D 12** uses a private D3D12 device. **Helper** runs NR in a separate process. **Details** reports the backend in use.
3. **API-specific options.** **Allow cross-queue passes** permits an experimental split across eligible DX12 queues. **Use Direct3D 9Ex** requests the faster 9Ex route in DX9 games and takes effect after a restart.
4. **Video memory check and VRAM margin.** **Careful** respects the game’s memory budget. **Relaxed** allows about 1 GiB beyond budget. **Off** skips the check. **VRAM margin** reserves headroom for the game. Zero selects the automatic 512 MiB margin.
5. **Grace (seconds).** How long Uplift keeps NR resources after you disable it. A quick toggle within this interval can reuse them.
6. **Resume and retry.** **Resume when VRAM frees up** resumes a memory pause. **Retry automatically after a failure** retries after 1, 2, 4, 8, 16 and 30 seconds, then waits for a setting change or **Retry now**.

With FG active, a single **On Present** pass can run up to four times per real-frame interval at 4× if ReShade receives all four displayed frames. More passes multiply that work. For a once-per-real-frame comparison after the game’s post-processing, use **Before Framegen** and verify the recorded stage. An **After DLSS** pass also runs on a real frame, earlier in the pipeline.

Fresh 64-bit settings select **Before Framegen** for the shared Present route. Existing Off and On Present choices are retained. When Uplift has observed the required handoff, the placement can be switched during the session. If startup-only device features were unavailable, select the appropriate backend and restart the game before testing again. [Turning frame generation on after selecting On Present](#turning-frame-generation-on-after-selecting-on-present)

The Vulkan selector sets a starting backend. Native can fall back to the private Direct3D 12 path, then to the helper if needed. Selecting Helper starts there. Native Vulkan DLSS-stage placements require native support at device creation. A failure confined to native Present can leave the DLSS stages available. On 64-bit DXVK, Before Framegen still requires a verified Vulkan/Streamline presentation route.

### Runtime and logging

![Runtime and logging controls with the default search path and Info logging](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/runtime-and-logging.png)

1. **Runtime path.** An empty field searches for `nvngx_dlssnr.dll` in `GITC-Uplift` next to the add-on, then beside the add-on, then beside the game executable. A path change takes effect on the next game start.
2. **NGX hooks.** **Off (safe mode)** disables NGX hooks on the next start. NR then uses Present placement.
3. **When another NR producer runs.** **Yield** stands down while another NR tool is active. **Observe** keeps Uplift running.
4. **Log level and NVIDIA indicator.** Log level controls the detail written to `ReShade.log`. The optional NVIDIA indicator is shown from the next NR load.

### Tuning Keep faces

Enable **Look → Characters → Keep faces** and open **Advanced → Face mask tuning**. Use a frame with a face, hair and at least one bright edge. Turn on the mask preview so you can see which pixels a change affects.

![Face mask tuning for previewing skin coverage and adjusting its threshold, strength and edges](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/keep-faces-tuning.png)

1. **Show the face mask.** Tick to preview protected skin in magenta. Untick to judge the final image.
2. **Mask threshold.** Raise it to remove faint speckles around bright glints. Lower it if the mask barely detects faces.
3. **Full protection at.** Lower it if the mask only covers patches of a face. Raise it if clothes or hair also receive protection.
4. **Mask strength and Mask softness.** Strength changes the amount of protection. Softness smooths blotchy or flickering edges. Reduce either if protection spills onto nearby surfaces.
5. **Edge falloff.** Reduce it if light glows outside a character. Increase it if an outline shows a dark rim.

![Lighting density, speck removal and colour-based filling of the face mask](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/keep-faces-fill.png)

1. **Lighting density.** Raise it when bright edges on a character leave glowing spots. Lower it if lighting fades near the edges of a face.
2. **Remove specks.** Small bright specks up to this size keep the ordinary NR result. Higher values also affect tiny facial details. Zero disables speck removal.
3. **Fill skin by colour.** Enable to extend protection into nearby skin of a similar colour, including shadowed skin.
4. **Fill radius and Colour tolerance.** Increase the radius to reach larger gaps. Increase tolerance to include a wider range of skin colours. Lower tolerance or disable the fill if hair or clothing turns magenta.

For **specks on glints**, start with Remove specks or Mask threshold. For **glowing spots**, try Lighting density. For **holes in shadowed skin**, increase the fill radius or colour tolerance while watching nearby hair and clothes. Turn off **Show the face mask** for the final check.

## Details

Use Details when the image or performance differs from what you expected. Its table reports the passes that actually ran. In a narrow overlay, each pass’s fields are stacked together so their values remain readable.

![Details table with two recorded passes at On Present, their networks and styles, dimensions, motion and memory use](https://raw.githubusercontent.com/wiki/ghostinthecamera/GITC-Uplift/images/details.png)

1. **Runtime facts.** Read the backend, display dimensions and colour space, and FG state. This recording used a Direct3D 11 game with the D3D12 bridge and FG off.
2. **Recorded passes.** Read across each row for the stage, runtime-confirmed network and style, NR size, and motion actually used. Here P1 and P2 both ran **On Present**, with **Legacy / B** and **Legacy / A** respectively.
3. **VRAM and diagnostics.** The memory line separates runtime use from Uplift intermediates when both are available. Supported FG routes also show observed real frames, ReShade Presents and Present-pass runs over a measured interval.
4. **Restore all defaults.** Click and confirm to reset the settings and hotkey. The Enable switch keeps its current state.

When reporting a problem, include the status card, any red safety banner, the recorded pass rows and the relevant portion of `ReShade.log`. For an FG issue, include the game’s FG multiplier, the **Present with frame generation** choice and the FG activity readout when it appears.

## The card's messages

| Message | What to do |
|---|---|
| **NR is off** | Tick **Enable**, press your bound hotkey, or choose **Turn on**. |
| **The NR runtime was not found** | Put `nvngx_dlssnr.dll` in the `GITC-Uplift` folder beside the add-on, or set **Advanced → Runtime and logging → Runtime path**. Restart after changing the path. |
| **Move nvngx_dlssnr.dll** | Move the NR DLL from beside the game executable to the add-on’s `GITC-Uplift` folder as directed by the card. |
| **NR failed** or **NR’s evaluate failed** | Read the NVIDIA error in `ReShade.log`, check that the NR runtime matches the GPU, and use **Retry now** when offered. |
| **Waiting for a usable frame** | Let resizing finish. If the reason is frame size, raise the game or window resolution to the minimum shown. |
| **Another NR tool is running** | Remove the competing NR add-on or use **When another NR producer runs** to explicitly choose the desired behaviour. |
| **Not enough video memory for NR** | Lower working resolution or pass count, or free GPU memory. Check **Video memory check** and **VRAM margin** under Advanced. |
| **Keep faces paused** or **Keep faces stopped** | The base passes can continue. For a pause, free memory or lower working resolution. For a stopped face pass, toggle **Keep faces** off and on to retry. |
| **Before FG unavailable** | Read the reported handoff, motion or mask reason. Check whether a pass actually ran in **Details**. |
| **SAFETY LATCH ACTIVE** | Read the feature and reason in the red banner. Use its specific next-launch or retry action. |

[Installation and troubleshooting](https://github.com/ghostinthecamera/GITC-Uplift#if-somethings-wrong) · [Back to the README](https://github.com/ghostinthecamera/GITC-Uplift#readme)
