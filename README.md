<p align="center">
  <a href="https://esterhq.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="media/ivory.png">
      <img src="media/ink.png" width="258" alt="Ester">
    </picture>
  </a>
</p>
<p align="center">The local AI video studio for Mac.</p>
<p align="center">
  <a href="https://esterhq.com/"><img alt="Coming soon" src="https://img.shields.io/badge/status-coming%20soon-e88641?style=flat-square"></a>
  <a href="#mac-requirements"><img alt="macOS · Apple silicon" src="https://img.shields.io/badge/macOS-Apple%20silicon-222222?style=flat-square"></a>
  <a href="https://github.com/EsterHQ/Ester/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/EsterHQ/Ester?style=flat-square&amp;label=stars&amp;color=222222"></a>
</p>

<p align="center">
  <a href="https://esterhq.com/">Website</a> |
  <a href="#one-pulse">One Pulse</a> |
  <a href="#made-with-ester">Films</a> |
  <a href="#from-footage-to-final-cut">Workflow</a> |
  <a href="#mac-requirements">Requirements</a>
</p>
<p align="center">⭐ <strong>Star Ester on GitHub</strong> to find it again at launch.</p>

### One Pulse

**How does a jellyfish hunt while it swims?** Follow one pulse from the rim of a sea nettle’s bell to its trailing tentacles. Turn on sound for the narration.

https://github.com/user-attachments/assets/2c77a496-6ffe-4180-9217-f134f77f7e9a

We generated all five shots from text on a Mac and cut them together in Ester. Listen for the double beat as the camera moves in on the bell. At the end, the dark water between the tentacles gives way to a whole bloom of jellyfish.

| Making *One Pulse* | 24 seconds · AI-generated short documentary |
| --- | --- |
| Video model | FastWan 2.2 TI2V 5B (Q8) |
| Hardware | MacBook Pro · Apple M5 Pro · 18-core CPU · 20-core GPU · 24 GB unified memory |
| Local generation time | **4 min 49 s** total for the five shots, excluding narration, editing and export |
| Picture | Five 5-second clips at 768 × 432, 16 fps · retimed and scaled to 1280 × 720, 24 fps |
| Sound | Kokoro narration · original score *Undercurrent* · sound effects synthesized in Ester |

<details>
<summary><strong>See the five prompts and generation times</strong></summary>

**00:00.00 · The ascent** &nbsp; 66.1 s to generate

> A wide shot in a blue ocean abyss. A small golden amber sea nettle jellyfish slowly rises from the lower left into a soft shaft of sunlight, suspended in a vast expanse of dark navy water. Its round translucent amber bell contracts and relaxes. Fine long tentacles trail in the current. A few particles drift, catching the light. The jellyfish occupies a quarter of the frame. Cinematic underwater nature photography, locked camera, one continuous shot.

**00:04.50 · The bell** &nbsp; 57.6 s to generate

> Extreme macro underwater nature documentary. A close side view of the curved edge of a golden sea nettle jellyfish bell. Delicate orange radial lines and milky translucent tissue, sharply focused against deep blue water. The scalloped rim folds inward as the bell squeezes then unfurls as it relaxes. The translucent dome fills the upper frame. Golden ruffled arms hang underneath. Rich cinematic side light. A steady, uninterrupted shot.

**00:08.25 · The stroke** &nbsp; 46.0 s to generate

> Underwater wildlife documentary. A single luminous amber jellyfish swims upward through deep midnight blue water. Its translucent bell contracts and opens in strong rhythmic pulses, propelling it diagonally toward the upper right. Long delicate golden tentacles stream behind and curl in the current. Tiny suspended particles drift past. Sunbeams from above catch the rippled edges of the bell. Medium close-up, side view, graceful natural motion, steady camera, one continuous shot.

**00:13.50 · The tentacles** &nbsp; 57.4 s to generate

> Underwater wildlife macro cinematography, looking up from below a glowing amber jellyfish swimming toward the surface. The camera slowly tracks through long delicate waving orange tentacles as they drift past the lens. A translucent orange bell near the top left, long golden filaments and frilled arms undulate in a slow current, deep midnight blue water, floating specks of plankton glint in soft light. Smooth motion, a single shot.

**00:18.75 · The bloom** &nbsp; 62.0 s to generate

> Wide underwater natural history film. A bloom of luminous golden sea nettle jellyfish drifting in a vast dark blue ocean. Each jellyfish has a translucent amber dome and delicate long tentacles. One drifts slowly up past the left of the camera. Many smaller jellyfish recede into the distant blue water. Soft shafts of sunlight filter from the surface above. Gentle steady forward camera drift, cinematic depth, a single continuous shot.

</details>

<details>
<summary><strong>Read the narration</strong></summary>

Watch the edge of this jellyfish.

As the bell contracts, it pushes water back, and the jellyfish moves forward.

Now follow the water.

The current sweeps tiny animals into a curtain of stinging tentacles.

For a sea nettle, every swimming stroke is also a hunt.

Learn more about [sea nettles](https://www.montereybayaquarium.org/animals-the-ocean/animals-a-to-z/sea-nettle) and [how their swimming currents carry prey](https://dornsife.usc.edu/heidelberg/wp-content/uploads/sites/282/2023/12/1997_Ford_et_al_Chrysaorrha.pdf#page=5).

</details>

### Made with Ester

Three short films edited from existing footage. Select a poster to play the full cut with sound.

[![Play ZEST, a five-second vertical ad for three citrus sodas.](media/zest-art.jpg)](https://esterhq.com/media/zest.mp4)

**Three flavors in ten beats.** Each cut lands on the music. The opening caption builds one word at a time.

[![Play Whiteout, an eleven-second snowboarding film in orange and blue.](media/whiteout-art.jpg)](https://esterhq.com/media/whiteout.mp4)

**Six shots, one palette.** A screen print treatment carries the orange sky and deep blue shadows from the first jump to the final spray of snow.

[![Play Coast Run, a ten-second car chase across a suspension bridge.](media/coast-art.jpg)](https://esterhq.com/media/coast-run.mp4)

**Two cars in black and white.** Watch the reflections move across the bodywork as the camera cuts from wheel height to a bird’s-eye view.

[Film credits and licenses ↗](https://esterhq.com/third-party-notices.txt)

### From footage to final cut

Run models from Hugging Face on your Mac. Bring your own AI agent, describe the edit in plain language, and review the proposed cut on the timeline.

> Make a five-second vertical ad. Open with the grapefruit can, cut to the beat, and hold the last shot for a second.

**01 &nbsp; Bring your footage.** Start with the product shots and a music track. Describe the format, the timing and the moment you want to open on.

**02 &nbsp; Review the cut.** Play the proposed edit beside the original. Try a different opening or keep the take you like.

**03 &nbsp; Finish on your Mac.** Nudge a caption, adjust the crop, or trim the last few frames. Export an MP4 and keep the project for the next revision.

### Mac requirements

Ester is in development. This repository is a preview. The app and source code are not available here.

<details>
<summary><strong>View target specifications</strong></summary>

- **Mac** with Apple silicon. Intel compatibility is unconfirmed.
- **macOS** 13 Ventura or later.
- **Python** 3.9 or later.
- **Storage** for your footage, exports and any models you choose to download.

These targets may change before release.

</details>
