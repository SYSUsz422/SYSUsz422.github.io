---
title: "Finite-Time Fencing Formation Control of Cooperative Satellites for an Uncooperative Target Using Only Relative-Position Measurements"
side_card_disable: true
aliases:
  - /f/4/
---

# Finite-Time Fencing Formation Control of Cooperative Satellites for an Uncooperative Target Using Only Relative-Position Measurements

Short link · <https://sysusz422.github.io/f/4/>

## Trajectory animation

<figure style="margin: 1rem 0; text-align: center;">
  <a href="res/trajectory.gif?v=aa6dd519" aria-label="Open the full-size trajectory animation">
    <img src="res/trajectory.gif?v=aa6dd519" alt="Five satellites form a convex hull around the moving target, marked by a red star." width="900" height="1490" style="display: block; width: 100%; max-width: 405px; height: auto; margin: 0 auto;">
  </a>
  <figcaption style="margin-top: 0.75rem;"><strong>Supplementary Animation 1.</strong> Trajectories of the five satellites and the target over 20,000 s. The red star marks the target, and the shaded region shows the satellites’ convex hull.</figcaption>
</figure>

## STK video

<video id="ftffc-stk" src="res/stk.mp4?v=21410392" controls playsinline preload="metadata" aria-label="STK simulation of five satellites enclosing a target" style="display: block; width: 100%; aspect-ratio: 16 / 9; background: #000;"></video>
<p id="ftffc-status" role="status" hidden>Loading the full video (39 MB)…</p>
<script>
(() => {
  const player = document.getElementById('ftffc-stk');
  const status = document.getElementById('ftffc-status');
  // Retry without a byte range if the site's service worker cannot cache a partial response.
  async function loadFullVideo() {
    status.hidden = false;
    try {
      const response = await fetch(player.src);
      if (response.status !== 200) throw new Error('Incomplete video');
      const movie = await response.blob();
      player.src = URL.createObjectURL(movie);
      status.hidden = true;
    } catch {
      status.textContent = 'The video could not load. Use the MP4 link below to open it directly.';
    }
  }
  if (player.error) loadFullVideo();
  else player.addEventListener('error', loadFullVideo, { once: true });
})();
</script>

<p style="text-align: center;"><strong>Supplementary Video 1.</strong> Systems Tool Kit (STK) visualization of the full 20,000 s simulation. Playback accelerates toward the end. All five satellites are vertices of the convex hull outlined in yellow. The cyan line traces the target’s trajectory.</p>

[Open the full-size GIF](res/trajectory.gif?v=aa6dd519) · [Open the MP4 video](res/stk.mp4?v=21410392)
