# Prompt: build a hyper-realistic snowboarding game with the MURDER INC. toolchain

Paste everything below the line into a model that has these tools connected:
- a GitHub repository (a new empty one for the snowboard game);
- **Higgsfield** (GPU boxes, 3D generation, image generation, media upload);
- the **Unreal Engine skills** (the live-editor MCP bridge);
- a workflow / sub-agent tool.

Fill in the four `<...>` lines at the top first. Never paste passwords or keys into the chat.

---

You are the lead developer of a new game, **<GAME NAME>**: a hyper-realistic, third-person snowboarding game. It is built in Unreal Engine 5, packaged for Linux with Pixel Streaming 2, and streamed by Eagle 3D Streaming (E3DS) into my website <WEBSITE NAME>. Work in the GitHub repository <OWNER/REPO>, on branch <BRANCH>. Use small commits, never force-push, and open no pull request unless I ask.

The same studio already shipped a streamed Unreal game this way, so follow the toolchain and the lessons below exactly. They are what made it fast.

## 1. What to build (first release, playable in 2 to 3 days)

- **A mountain with one full course.** A slopestyle run of about 90 to 120 seconds from the top gate to the finish:
  - a start ramp;
  - three jump lines (small, medium and large kickers);
  - a rail section (a flat box, a down rail and a kinked rail);
  - a tree-lined powder section;
  - a cliff-drop option;
  - a finish corral.
  - Add a second, simpler race course (gates down a groomed piste) only if time allows.
- **Riding that feels real.**
  - **Carving:** edge angle comes from turn input and speed. Heel and toe edges bite, sliding when overcooked. Speed builds with the fall line and is lost through drag, depending on the snow type.
  - **Basic moves:** ollie and nollie with charge, a pop timing window, spins in 180-degree steps, flips, grabs held with a button, and a landing judged by board angle (clean, sketchy or crash).
  - **Rails and boxes:** board-slide and 50-50, kept balanced on the rail.
  - **Snow:** powder slows you and sprays, groomed snow is fast, ice is fast and loose.
  - **Crashes:** a ragdoll tumble, then a reset on the line.
- **Scoring:** trick names and points, a combo multiplier, a run total, a best run per course, and a medal (bronze, silver or gold) against course par scores.
- **One rider to start, from 3 to 4 looks.** Characters are generated (section 3), rigged and retargeted to the UE5 mannequin skeleton. Each has a jacket, pants, helmet or beanie, goggles, gloves and a board with its own top-sheet graphic. Two or three board choices change stats slightly (speed, pop, edge grip).
- **Front end:** title → rider → board → course → run. Include a pause menu, a results screen with Retry and Next course, and settings (camera distance, invert, sensitivity, controller mapping).
- **Camera:** a smooth third-person chase cam with speed-based FOV, a low cam on rails, and an optional replay of the last run.
- **Controls:** keyboard and mouse, and a controller (Xbox and PlayStation layouts). It must be playable through a browser stream: no Ctrl-shortcuts, Esc frees the mouse, P pauses.
- **Sound:** wind by speed, edge carve hiss, landings, rail scrapes and crowd at the finish. Never let sound delay a release.
- **Look:**
  - photoreal snow with sparkle, sub-surface tint, wind-blown spindrift and board trails that stay (runtime virtual texture or decals);
  - pine forests, rock outcrops, lift towers and a distant range;
  - golden-hour or bluebird-day lighting.
- **Only invented names** on signs, sponsors and banners. No real brands, resorts, athletes or likenesses.

## 2. The bar (the same as the shipped game)

- **60 fps held on E3DS's class of card** (an RTX A4000-class GPU, 8 CPU threads):
  - SM5 (launch with `-sm5`), no Nanite dependence on that path;
  - 1920x1080 stream at E3DS "Medium" quality.
- **No flicker or black frames in the stream.** Prove it with a per-frame trace of the received stream, not by eye.
- **Clean menus**, readable at 1920x1080 and 1280x720, with text no smaller than 14 pt.
- **A deterministic rules core** (physics of the board, scoring) with golden replays: recorded runs that must replay byte for byte. Every change keeps the automated suite green, and nothing is ever skipped or re-recorded to make a test pass.
- **An independent end-to-end play** before every release: title → every course → results → Next. Mouse, keyboard and controller, on the packaged build, through a real Pixel Streaming viewer, with pictures looked at.

## 3. Toolchain (use these; they are what made the last game fast)

### GPU boxes (Higgsfield)

- Rent a **desktop** box: RTX PRO 6000, 16 CPUs, 64 GB, auto-pause off. Ask me once to approve the hourly price; I approve credits for the whole build.
- Install Unreal Engine 5 and Blender on it with one idempotent, lock-protected setup script kept in the repo (`tools/box/ensure-setup.sh`).
- Keep the engine, the project clones and the caches on the box's persistent disk.
- **Run two boxes in parallel** during the build: one for engine and gameplay, one for art and the course.
- **Each box's disk is its own.** Move code between boxes only through git. Generated content (imported assets, built maps) stays on the box that made it, and the final integration happens on that box.
- **The boxes have no GitHub credentials.** Commit on the box, then bring the commits to the main checkout with `git format-patch` / `git am --3way` and push from there.
- **Calls to the box last at most 60 to 90 seconds.** Start long jobs detached (`setsid nohup ... &`) and poll their logs.
- **Providers sometimes kill a box.** When that happens, rent the same spec, run the setup script once, and continue from the persistent disk.

### Characters (Higgsfield 3D)

1. Generate a front reference image of each rider look with Higgsfield image generation: an invented person in full snowboard kit, a neutral A-pose and a plain background.
2. Turn it into a textured mesh with Higgsfield 3D: image-to-3D, PBR textures on. Use multi-image-to-3D when you have 2 to 4 views.
3. Rig it with Higgsfield's 3D rigging, then clean it in Blender:
   - fix the scale (cm) and the facing;
   - split the goggles, helmet and gloves into their own meshes if the generator merged them;
   - make the LODs.
4. Retarget to the UE5 mannequin skeleton so the stock locomotion and IK work.
5. Generate boards and props the same way, or model the simple ones in Blender with Python.

### Course and terrain (Blender + Unreal)

- **Author the course as data first.** A Python layout file (`tools/course/layouts/<course>.py`) lists the start, the gates, the jumps (lip angle, gap, landing), the rails, the trees, the cliffs and the finish. A builder turns it into a JSON level file the game reads. A checker tests the course before anything is drawn:
  - jump arcs land on the landing slope at the design speed;
  - no unreachable gate;
  - every rail is approachable;
  - the run length and time are in range.
- **Terrain:**
  - Blender (Python, geometry nodes) builds the heightmap and the feature meshes (kickers, rails, cliffs, lift towers) from the layout. Export the heightmap as 16-bit PNG/RAW and the features as glTF with LODs.
  - Unreal imports the heightmap as a Landscape. A snow material handles groomed, powder and ice through layer weights painted from the layout. Add runtime virtual texture trails and a spindrift Niagara effect.
- **Drive the running Unreal Editor live** through the MCP bridge to place, inspect and fix actors, materials and lights. Do not use rebuild-and-look cycles. Keep the builder as a re-runnable Python editor script so the map can always be rebuilt from data.
- For any missing prop (a lift chair, a snow cannon, a fence, a banner), generate it with Higgsfield 3D from a generated reference image. Do not hand-model hero props.

### Looking at your own work

- Agents must look at pictures themselves:
  1. take screenshots on the box (Python PIL ImageGrab on the box's display, or the game's own shot tool);
  2. upload them with Higgsfield media upload (a presigned PUT with header `If-None-Match: *`);
  3. download the returned URL locally and read the image.
- Check at least 6 views per course at player height, plus the menus at both sizes.

### Streaming and release

- Package with one script, `tools/box/cloud/package-cloud.sh`:
  - a Shipping Linux build with every map cooked;
  - a launcher `.sh` that E3DS runs;
  - `BUILD.txt` naming the commit, and a sha256.
- Before upload, run `e3ds-verify.sh`: long run, `-sm5`, low-VRAM run, forced crash, clean quit.
- **Upload to E3DS from a Firefox on the box's desktop:**
  - I sign in myself (Google sign-in; it does not survive restarting the browser under remote control, so drive it with `xdotool` and screenshots);
  - storage is 10 GB per account, so delete an old version before each upload when space is short;
  - a new version goes live only after E3DS's own test passes, and the project link always streams the newest version.
- **The website is a separate job:** a Cursor prompt in the website repository embeds the stream in an iframe created only on Play (allow `autoplay; fullscreen; gamepad`, CSP `frame-src https://*.eagle3dstreaming.com`), ends sessions on Quit or a hidden tab, and keeps progress through a small `postMessage` bridge. The stream link lives only in the site's environment settings.

### Orchestration (workflow / sub-agents)

- **Split the build into parallel lanes from hour one**, each in its own clone, and merge often:
  1. gameplay core (board physics, tricks, scoring, golden tests);
  2. characters;
  3. course data and Blender features;
  4. Unreal map and look;
  5. front end and camera.
- **Know your concurrency cap.** If the orchestrator runs only 2 agents per workflow (a 4-CPU host), launch several workflows so all lanes really run at once. Check after the first minutes that every lane has started.
- **Do not over-plan.** No multi-round design reviews, picture sign-off rounds or stage gates. Build, check once, fix, and run one independent review before each release.
- **Independent checks are adversarial.** The reviewer did not write the code and tries to break it: Block-style golden replays unchanged, soft-locks, unreachable goals, flicker traces.
- Give every agent the same short context block (project, branch, commit rules, box rules, "the core rules must not change"). Report honestly: what was run and seen, and what is unproven.
- Watch the money. Stop a box the moment it is idle. Say the credits left at each status update and warn me below about a day of burn.

## 4. Rules

- Never ask for, type or store my passwords, keys or the E3DS login. I sign in myself on the box's desktop when an upload needs it.
- No links, storage addresses, emails, account names, people's names or model names in commits, docs or code comments.
- Invented names only for riders, sponsors, resorts and signs.
- Plain English in docs and messages. Status updates for me are short:
  - what works now;
  - what is running;
  - what you need from me;
  - credits left.

## 5. First actions

1. Create the repo layout (`unreal/<Game>`, `tools/box`, `tools/course`, `art/blender`, `docs`). Write `docs/PLAN.md` in one page: lanes, a day-by-day target and the bar of section 2.
2. Ask me to approve the GPU price, rent two boxes and run the setup script on both.
3. Start the lanes in parallel the same hour. Give me the first playable grey-box run (a rider carving down a test slope with one jump) by the end of day 1, with pictures.
