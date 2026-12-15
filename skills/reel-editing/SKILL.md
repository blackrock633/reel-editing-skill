---
name: reel-editing
description: Create, revise or recover Noah’s short videos and Instagram Reels from takes, scripts or concepts. Use for editing through export and cleanup. Skip unrelated work and standalone writing.
---

# Edit a reel for Noah

Make the viewer curious about something Noah is actually doing, learning or questioning. He is a university mathematics student, AI builder and startup co-founder. Let a particular observation, honest uncertainty or small personal detail carry that identity. Keep his conversational rhythm and dry humor. Avoid sales language, motivational conclusions, stock montages and effects used merely to signal excitement.

For production, make routine editorial decisions independently and deliver a playable MP4. Follow the current brief over these defaults. If given only a concept or script, look for clearly relevant supplied material. Use original diagrams, typography or screen demonstrations when they can tell the story faithfully. Never simulate personal experiences or fabricate Noah’s speech. If a necessary recording is missing, prepare the usable script and shot list and request only that recording.

## Start small and protect the work

1. Identify the intended sources, requested outputs and any interrupted run. Read its checkpoint and verify the latest timeline, usable media and processed audio before regenerating anything. Keep unrelated projects and old exports outside the input set.
2. Before generating files, create a private, unique local scratch directory with `tempfile.mkdtemp` or equivalent, preferably outside cloud sync. Record its resolved path and run ID in a small, uniquely named project handoff. Maintain a manifest of every creation including scripts, logs, staging files, caches and deliverables. Register paths and purpose before writing, then record ownership, disposition and identity (device and inode where available). Direct tools and temporary output there. Reference originals in place.
3. Check free space on scratch and destination volumes, cloud residency and actual source readability. List the original recordings supplied for this edit by exact path, including unused takes. Budget for downloads, peak scratch, final encoding and margin. A capped video plus audio in bits/s times seconds divided by eight estimates output bytes before overhead. Recheck before expensive stages. If tight, read one source at a time, stream selected spans, shrink previews or skip caches. Avoid simultaneous cloud recalls, full-source copies, image sequences and duplicate masters. Never reclaim space from someone else’s files.
4. Prefer installed FFmpeg/ffprobe, existing Python environments, cached models and licensed fonts. NumPy/SciPy, OpenCV, Pillow and local Whisper are useful, all replaceable. Inspect unfamiliar code and licenses before use. Avoid repeated installs, large per-run environments, external uploads and fresh research for solved steps. Keep shared caches separate from run-owned files.

Update the checkpoint at selection, picture and sound lock, export and validation. Record inputs, selected source ranges, timeline rate, current decisions, dependencies, manifest path, validation state and next step. Keep it small enough to resume without account history.

## Find the story in the recordings

- Probe streams for orientation, dimensions, color, start times, frame timestamps, audio channels and sample rate. Review every candidate take across its duration before choosing. Start with sparse timestamped contact sheets and complete speech transcripts, then inspect motion and sound around promising lines, gestures, pauses, glare and cuts. Check the very beginning and tail manually. Speech recognition sometimes drops the best opening.
- For local transcription, a cached faster-whisper model with word timestamps, a 16 kHz mono analysis stream and a short vocabulary prompt works well. Choose the spoken language. Check names, notation, numbers, negations and false starts against source and brief. Use word times to find regions, then use actual audio and frames to set boundaries.
- Write one sentence describing what the viewer should understand or feel by the end. Map each necessary idea to its strongest available delivery. Compare clarity, conviction, natural cadence, expression, light, motion, noise and continuity into the next line. Prefer an intact phrase when a splice gains little. A take with a weak opening may contain the best explanation.
- Begin where interest starts, often within two seconds. Try a specific admission, surprising result, unresolved question or demonstration. Cut greetings, throat-clearing and explanations of a joke when they delay the next idea. Before dropping a substantive point for time, look for a shorter delivery in another take. Preserve reasoning and qualifications. For mathematics, show the key step. For a project, show what changed. For a diary, leave space for a real reaction. Let the material determine length and order.
- End on the most meaningful result, doubt or human moment. Return to the speaker if expression adds more than the insert. Avoid obligatory introductions, punchlines, calls to action or a fixed series template.

## Cut by ear, then lock the clock

Build a small edit list with clip ID, source ID, source start in seconds, duration in output frames, gain, words and visual overrides. Derive all output starts cumulatively. Keep alternatives as decisions or short audition windows. Audition the dialogue assembly before detailed graphics. If the opening is uncertain, compare a few short variants including the following line. Change delivery, pause, reveal or return timing and stop once the intended beat reads clearly.

Trim repetitions and aborted syllables at low-energy boundaries. Keep breaths that give an idea weight. Review both sides of every splice at normal speed. Listen for doubled phonemes, clipped consonants, unnatural pitch changes and suddenly different traffic. Recut or switch take before applying effects. Never combine fragments to create a claim Noah did not make. Avoid indiscriminate silence removal and global speedups.

Use a single constant-rate timeline, usually 30 fps for mixed phone recordings. Preserve a coherent native cadence when appropriate. Decode by presentation timestamp and sample at output times, accounting for stream offsets, rotation and variable rates. Avoid reinterpreting source frame numbers at another rate. Map absolute frame boundary `f` to audio sample `round(f × 48000 / fps)` using the exact rational rate. Subtract adjacent boundaries for segment lengths to prevent cumulative drift. Drive cuts, captions, inserts and sound cues from this same clock.

## Build continuous sound

- Keep a 48 kHz master. Check channels before downmixing. Compare raw and cleaned speech at equal loudness. For street rumble, try a gentle high-pass near 65 Hz and light speech enhancement such as locally available DeepFilterNet. Pad the tail if needed, compensate processing latency and verify length and waveform alignment by correlation. Back off if consonants smear or the voice sounds metallic.
- Match levels by phrase, preserve quieter delivery and smooth gain rides. A little original sound blended back during quiet stretches can restore texture. Reduce that blend as the noise rises. Use short fades around 5–10 ms at clean speech edges. Bridge changing background levels with a quiet bed from speech-free gaps in the same location, using longer equal-power overlaps around half a second. Keep stereo perspective and avoid audible loops or carrying a location into a new scene.
- Use gentle corrective EQ, compression and linked peak protection only where needed. Start near −15 LUFS integrated with true peaks below −1.5 dBTP, then measure the encoded AAC. Keep speech intelligible on a phone. Natural ambience can carry the whole edit.
- Use a licensed effect only when it helps a specific beat. Align its audible transient, accounting for leading silence, to the visual reveal after the setup word clears. Leave the image readable, then cut away before the effect explains the joke. Check the next line stays clear.

## Compose for the phone

- Prefer clean cuts. Check eyelines, movement and exposure across joins. For walking shots, track eyes and chin on small previews with a tool such as OpenCV YuNet. Reject unreliable detections, interpolate short gaps and smooth within each shot. Correct part of the bob while retaining intentional turns. Try a 6–8% crop only if needed and there is headroom. Clamp translation to real pixels and fall back to a stable manual crop. Smooth shadow lift over time, protecting highlights and natural skin tone.
- Show a photo, screenshot, diagram or supplementary clip when it supplies evidence, context or a change of place. Time it to the relevant thought. Respect orientation and aspect ratio. Crop away notifications, identifying details and unrelated UI. Preserve actual digits and labels. Use negative space, a restrained hold or slight drift. Check readability at phone size. Keep confidential information out of frames and metadata.
- Time subtitles against the **edited mix**. Re-transcribe it when useful. Set whole thought groups on one or two lines, breaking at natural phrases. Avoid revealing punchlines early, flashing isolated words, bouncing type and constant keyword highlights. Keep wording faithful. Put verified context absent from speech in a clearly distinct, sparse annotation.
- At 1080 × 1920, try a warm-white semibold sans such as DM Sans around 60–64 px, a fine dark edge and soft shadow. Measure actual glyphs, aim for roughly 840 px usable width and start near 73% frame height, slightly left of center. Adjust for face movement, bright backgrounds, controls and bottom UI. Reflow before shrinking. Move the whole cue on a shot boundary if it covers an important detail. Check the first, middle and last frames of tricky cues. Burn text at output resolution.

## Render and verify

Stream only selected source spans through the crop, color and overlay stages to one encoder. Relink previews to originals and check corresponding frames. If originals remain offline, disclose the affected spans and softness. Never pass an upscale off as native detail. Use a unique staged filename and a new final name outside scratch. Never overwrite an existing reel.

Default to portrait 1080 × 1920, square pixels, H.264 High, yuv420p, AAC stereo 48 kHz around 192 kb/s and MP4 fast start. For 30 fps try libx264 CRF 17–19, 12 Mb/s max rate, 18 Mb buffer and a two-second keyframe interval. Convert HDR to SDR deliberately when needed and tag actual BT.709 output correctly. Strip private metadata.

**Validation gates cleanup.** Inspect the encoded file, then verify the final path after promotion. Useful checks include

```sh
ffprobe -v error -show_streams -show_format -of json "$final"
ffmpeg -v error -xerror -i "$final" -map 0:v:0 -map 0:a:0 -f null -
ffmpeg -hide_banner -nostats -i "$final" -vn -af ebur128=peak=true -f null -
```

- Require a nonempty, playable file, full decode without errors, intended dimensions, cadence, frame count, sound and duration. Check presentation timestamps and A/V end difference within roughly one frame after accounting for encoder padding.
- Verify actual sync at the beginning, middle, end and suspect joins using lips, speech attacks or visible actions. Equal stream lengths alone cannot establish sync. Compare decoded sound to the locked mix and corresponding source frames. Investigate offsets greater than one output frame relative to a verified source event, any accumulating drift or perceptible mismatch. Correct a fixed delay once, and trace changing lag to the first bad boundary or rate conversion. For static compositions, verify intended cue and audio alignment.
- Watch at normal speed with sound and inspect muted phone-size frames. Check the hook, every insert boundary, final frame, subtitle accuracy, contrast, unexpected black or frozen frames, clicks, noise changes and effect timing. If direct listening or playback is unavailable, use decoded frame sequences, waveform comparisons, metering and re-transcription. State what was actually checked. Fix issues and repeat validation. If playability or sync remains uncertain, keep recovery state.

## Finish safely

On failure or interruption, retain a concise handoff and the minimum recovery state. Design scratch to stay small from the start. Never run blanket cleanup on failure, exit or a timer. On resume, verify the run ID, ownership and manifest before continuing. Unknown or unverified files stay untouched.

After validation, preserve the final MP4 and any explicitly requested deliverables. Stop task writers. Record free bytes per affected volume and allocated sizes of disposable files. Delete only confirmed current-task creations listed in the manifest. Include intermediate renders, extracted frames, temporary audio, rejected cuts, embedded subtitle sources, disposable scripts, project files, private caches and task-only dependencies.

Check paths and identities immediately before deletion. Restrict cleanup to the recorded scratch root and individually tracked external staging or handoff files. Reject path escapes, symlink traversal, replacements and shared resources. Preserve supplied stills, prior exports, shared tools and models, permanent skills, parallel work and unrelated files. Never sweep the project or system temp by age, pattern or directory name.

Move the listed original source footage to the operating system’s Trash after successful validation and confirmation that the final MP4 is saved outside scratch. This includes unused takes supplied for the current edit. Record these source paths separately from generated files in the manifest. Verify paths and identities again before deletion. Keep footage if the user requests it, if another active project relies on it, or if a requested editable project still needs it. Moving synced footage to Trash also removes it from the synced folder. Use the platform’s Trash operation and leave Trash intact. If Trash is unavailable or the operation fails, retain the footage and report why. If validation fails, retain the source footage for recovery.

Remove verified files individually and empty owned directories bottom-up. If unknown files or errors prevent cleanup, leave those items untouched, keep the manifest and a brief exception record, and report their paths. Otherwise remove the manifest, empty scratch root and handoff last.

Recheck the delivered MP4. Report its path, duration, format, key editorial decisions, QA limits and disk space reclaimed. Distinguish estimated allocated bytes removed from observed free-space change. Clones, snapshots and concurrent writes can make them differ. Report uncertainty honestly.
