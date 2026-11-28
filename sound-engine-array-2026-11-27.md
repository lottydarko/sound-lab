# THE SOUND ENGINE ARRAY — ARCHIVE (design of record, Nov 27, 2026)

Lotty's call: "we need a beautiful sound engine array." Not one audio system — a RACK of beautiful single-purpose modules, every one held to the sound law: realistic, sporadic, precise and delicate like ASMR, never overpowering; atmosphere matching; the floom standard.

## The modules
1. **DRIVE** — engine voices per vehicle class, tires per surface, wind per speed. (The rework of the current procedural driving sound — Lotty's verdict on the old one: horrible. This module is the apology.)
2. **CITY** — district ambience beds (D1 nightlife → D4 railyard), weather laid over, time of day inside the sound.
3. **OVERHEARD LIFE** (Lotty, Nov 27) — the city talking to itself: **people on the phone** (one-sided conversations — you hear half of everything, which is the surveillance city's native music), **people walking around** talking as they pass, **store owners** and vendors calling out, greeting, haggling, **gang members talking and taunting** — corner talk, crew banter, threats with jokes inside them.
4. **STEP** — footsteps per surface per shoe class. The tail behind you has footsteps; so does the man two places back.
5. **ROOM** — interior acoustics: metro tile, office carpet, stairwell concrete, the program's fluorescent hum.
6. **SKIN** — the small sounds: cloth, leather, a holster, a hand closing on a door frame, fingers on a wrist. The ASMR layer the snatch and grab animations play against.
7. **FIRE** — gunfire by weapon and by distance, impacts, and the FLOOM states blooming under all of it (explore / radio-on / danger-near / combat — plus the SILENT DRIVE state below).
8. **VOICE** — the spatial layer for produced dialogue: distance, occlusion, off-screen first (the sleuth's first line is always a voice with no visible speaker).
9. **STRINGS** (Lotty, Nov 27) — the poignant layer: cello trios, symphonies — **majestic but minimal, and reverbed**. Its home is the CUTSCENE register: "like a cutscene in a movie kinda sequence — a classical slowing and reflection of the mind." When the game slows down and thinks — story sequences, dawn after a kidnap, a man alone with what he's done — the strings carry it. Audio state: REFLECTION, beside the floom states; floom is dread, strings are grief and grandeur. **This layer is also THE MAIN THEME (Lotty, Nov 27): the classical register is the game's thematic identity and plays on the MAIN MENU — real orchestras only (the Musopen PD bank; Muse's synth strings are killed, they cannot go in the game), floom woven under where the moment wants both. Borodin's *In the Steppes of Central Asia* is crowned ("literally brilliant") — first candidate for the theme/menu seat. The shelf also feeds a separate classical radio station with a Russian announcer.**

## THE OVERHEARD LIFE CONTENT CHARTER (Lotty, Nov 27, 2026)
His words: "unique funny — educational witty — politically satirical — don't point at public figures in real life."
- **UNIQUE** — the abundance law applies to talk: no line the player hears twice in an hour; phone halves, store patter, and gang taunts are authored as banks, not loops.
- **FUNNY + WITTY** — the street is genuinely funny; comedy is Kaluga's pressure valve.
- **EDUCATIONAL** — real knowledge rides inside the banter (the «Волна Запада» principle, city-wide): history, science, how things work — witty, never lectured.
- **POLITICALLY SATIRICAL — FICTIONAL TARGETS ONLY.** Satire aims at the world's own powers: OKO, the eight companies, the chip-ID law, Kaluga's fictional government and its absurdities. **Never at real-life public figures** — no real names, no real politicians, no pointing outside the fiction. Satire speaks in ROLES, not people (Lotty: "just say the senator or some officials or local blah blah") — *the senator, some officials, the local administration*: archetypes everyone recognizes, nobody who exists.
- Voices: Russian, per the voice law (Piper synthesis, voiceSeed per citizen); the phone halves are Russian street Russian — half a conversation, the other half imagined.

## FLOOM — THE SILENT DRIVE LAW (Lotty, Nov 27, 2026)
"Yes — floom as well during silent radio drives." The radio exception, completed: radio ON → floom recedes to near-nothing. **Radio OFF while driving → floom IS the drive**: the flutes ride with the car on a silent dial — a man alone at night in a moving car, engine low, flutes blooming. Audio state: SILENT DRIVE, alongside explore / danger-near / combat.

## Integration law
- Modules consume worldEventBus + crimeDirector state; they never write to them.
- Every module can be SOLOED on the bench (the sound lab's proof scene) — beauty is judged per module, not in the mush.
- Production of overheard-life banks = Piper batches (the dialogue-bank pipeline), ordered after the playback system proves itself.
