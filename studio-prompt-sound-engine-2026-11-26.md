# FOR: GOOGLE AI STUDIO — THE SOUND ENGINE
## ARCHIVE / Kaluga. Director: lottydarko. His language, Nov 26, 2026.

In this simulation, the city is heard before it is understood.

Kaluga has a sound engine, and the engine is disciplined. It does not
shout. It places small, true sounds into the air the way weather
places rain: a phone ringing behind a door, a car passing two streets
over, a man sneezing on a platform, low chatter drifting out of a
café and gone. Realistic. Sporadic. Never stacked, never crowding,
never overpowering. Precise and delicate, close to ASMR — cascades of
soundscape that please the ears.

Every sound knows where it lives. A sneeze comes from the man who
sneezed, over there, at his distance, behind his wall. A car is heard
approaching, passing, leaving. Sound has a place, a direction, and a
distance, the way light does.

And every civilian owns a voice. The woman at the Severny platform
sounds like herself today, tomorrow, every time you pass her — her
voice is hers, assigned when she enters the world and kept for her
whole life in it. The crowd is not a noise. The crowd is people.

The atmosphere of every voice matches the place it speaks in: the
booth is close and dry, the street is open, the metro rings a little,
a voice on a telephone is a voice on a telephone.

---

## BUILDER'S NOTES (exact — these keep the build patchable)

- Repo: full-island-engine, current main (import from GitHub). Extend
  `src/sim/audio.ts`; if a new module is cleaner, name it
  `src/sim/soundscape.ts` and say why in the report. Existing
  DrivingAudioEngine behavior stays intact except where the driving-
  sound rework (separate brief) applies.
- SPATIAL: WebAudio PannerNode (HRTF) or distance-gain + stereo pan
  at minimum, driven by world positions of the emitting agent/vehicle/
  point. Distance falloff and a simple occlusion dim (indoor/outdoor,
  wall between) are in scope; full reverb modelling is not.
- PER-CIVILIAN VOICES: pedestrianSystem agents get a persistent
  `voiceProfile` at spawn (voice id + pitch + rate, drawn from a cast
  table). The same agent always uses the same profile. Profiles are
  data, listed in one table a director can retune. Voice lines
  themselves are produced offline (Piper/XTTS pipeline) — the engine
  plays files, it does not synthesize.
- THE DISCIPLINE (starting values — the director's ear is the final
  meter, retune the table, not the code): ambient Foley events are
  rare and Poisson-spaced (one every ~20–60 s per district zone),
  max 2 ambient layers under the beds, ambient Foley ceiling ≈ −24 dB
  under dialogue, no two "attention" sounds (ring, sneeze, shout)
  within 8 s of each other in the same zone. Beds (rain, room tone,
  crowd wash) sit low and continuous; events cascade over them.
- FOLEY LIBRARY: CC0 only, one folder `public/audio/foley/` with a
  manifest (file, source, license). Starter set: phone ring, car
  pass-by (L/R), sneeze (m/f), crowd chatter wash, café murmur, metro
  ambience, rain on glass, door, footsteps, distant siren (rare).
  Sounds are placed by the systems that own their sources:
  trafficSystem cars, pedestrianSystem civilians, radioSystem
  stations, metroSystem platforms.
- ATMOSPHERE MATCHING: per-zone acoustic presets (booth / street /
  metro / interior / telephone band-pass) applied to voices and Foley
  by zone, from one preset table.
- DO NOT touch: controls, physics, metro logic, the radio perception
  logic (sound serves it, never drives it), the billboard system.
- PROOF: a 60-second "listen walk" capture — spawn in D1, walk to the
  metro: beds, one phone ring placed indoors, one car pass with
  direction, one civilian bark in that civilian's own voice, all
  under the ceilings. Plus the three-line report: files added, the
  discipline table values used, frame/CPU cost.
- Muse verifies in the real repo and patches in.


## ADDENDUM (Nov 27, 2026) — THE FLOOM: adaptive combat soundtrack states

The game's general soundtrack is the FLOOM: three-minute ethereal flute suspense tracks (Obsession-score reference; recipe measured and filed in the design notebook — wandering dark low cluster, soft dark calls, true silences, movement structure). The audio engine must implement these STATES with smooth crossfades (2–4 s) between them:

- EXPLORE: floom plays at base level under the world.
- RADIO ON: when the player turns a radio on, the radio is the music — floom ducks to near-nothing (a bed under the station, not competing).
- DANGER NEAR: enemies near / detection filling — floom gets A LITTLE louder and DEEPER (add the sub layer, small gain lift). Horror grammar: no drums, no action-movie swell.
- COMBAT: firefight active — floom at its fullest (still under the gunfire; guns stay realistic and dry, floom is atmosphere).
- MISSIONS: the same states run inside missions, not only the open world.
- SLEUTH LAYER (from the notebook): one smooth long flute tone that fades in while a sleuth has eyes on the player and dies when the tail is lost — a separate single-tone layer over whichever state is active.

Tracks are produced locally (files delivered separately as floom_*.wav, 3:00 each); the engine chains/loops them seamlessly within a state. Frame/CPU cost of the state mixer goes in the three-line report.
