---
title: "Hearing the canyon: wind audio from measuring empty space"
date: 2026-11-16
summary: "How I rebuilt a decade-old flight obstacle detection system using a technique I never had the time to try. Then the MCPs came along."
tags: [unreal, game audio, systems, ai assisted dev]
image: card.jpg
---

![A title sequence. A delta-wing ship with teal engines skims low through a tunnel of concrete arches and a sunlit canyon of pillars, throwing up spray. The words FLIGHT FEEDBACK THAT YOU FEEL appear. It cuts to the editor: the same ship seen from behind, flying past an orange column among debug markers, with me on a webcam in the corner. It ends on WITH RAYS & FIELDS as the ship flies out of a rock tunnel.](title.mp4 "title")

*It's fun to weave though obstacles. The closer they are, the more fun it is. But you can't feel the wind blast on your face, so your systems have to sell it.*

You're **Iron Man** flying fast through a narrow canyon, carving and weaving through pillars and tunnels. You feel the turbulence of skimming the ground as dirt and dust kicks up. Threading the canyon walls, you hear a steady wind drone, layered with the tumble of rocks falling. A lone pillar goes by with a whoosh that peaks as you clear it. Narrows build into a howl, and a tunnel closes everything down into a low rumble.

In a movie, you know the path and can author content to fit it exactly. But how do you do this in a game, where the flight plan and environment change? How do you know which assets to play, and how to drive your VFX and cameras to adapt?

My original system used raycasts, but I've been mulling another idea for a while, leveraging something the renderer gives us for free. I never had the time, but almost a decade later, I have agents in the engine alongside me. I made the design calls, and the agents did the building and the measuring. This post compares the two answers to a tricky problem, with a little history on things I've worked on.

Can Unreal's MCP in 2026, paired with Opus, help me build a production game system end-to-end?

## The challenge

### What it has to hear

The system has to 'feel' the route before the player gets there. It has to tell a separate **obstacle** from a continuous **surface**, estimate how big each one is, and predict the moment of **closest approach** to the camera. Each passing sound needs its peak tied to that moment, so the sound crescendos at just the right time. The distance from that point in space to the camera, and the relative velocity must be accounted for. A wall shouldn't whoosh like a row of pillars, and a huge rock should sound bigger than a thin antenna. Sound designers will tell you that a sound made for those two things have very different lengths.

### While the player steers

The prediction also has to hold up while the player steers. Banking away from a pillar should dampen the sounds, but timing also changes. A diverging approach changes the formula. Threading between rocks shouldn't make sounds flicker and arrive at the wrong time, but that will happen if you're calculating for a straight line. The detection has to adapt to a changing **angular velocity** as well as changes in **speed**.

### All measure, some mark-up

Simple proximity triggers are impractical and inaccurate. Placing and tuning overlap events by hand across a whole canyon would be a lot of work to author and to maintain. The cues have to come from the geometry and the player's motion and the whole thing has to cost a fraction of a millisecond per frame. I did use a couple of tags here and there on objects I wanted a specific sound from. This gave me flexibility to choose, and affords some sonic variety so the whole soundscape isn't all modulated noise. I used tags for experimenting with metal cables, creating more of a 'zing'.

### The content challenge

Audio and visual assets must be able to cover the range of dynamics and textures. While you can use layering for intensity, you can't easy blend gaps in content length. The content should be parameter-driven, by the data provided by the system. For audio, you may have a good selection of different whooshes and whips, and you might go with just driving all of this through an RTPC in a WWise blend container. But you won't have the perfect asset for every occasion, for a specific size of the object, and the specific envelope asked of by the velocity. This is why I went with live synthesis in MetaSounds.

## Then: listening with rays

![A stand-in pilot flies toward a basalt column. A burst of amber rays spreads out ahead of it. The rays that hit fan across the column, and white markers show its two edges.](hero-rays.mp4)

*Rays explode outward from a look-ahead offset point ahead of the player.*

The original system read the geometry around the player with an array of raytraces from an origin point projected along the velocity vector. From there, traces read a grid of material responses, which layered sweeteners on top of the base wind loop. It didn't rely on actor tags.

The rays measured the width of the geometry to decide whether it was a pillar or a surface, and contiguous surfaces had metrics for whether they were **converging or diverging**. This was achieved by having two rays per angle, and the difference between their distances was measured. A sudden change in distance meant a pillar, and small deltas were an undulating surface. This decided whether to play a one-shot 'whoosh' for a pillar, or a wind 'loop' for a surface. The angle between the two arrays had to be tuned carefully.

A detection closer to the ray source meant the calculation had to be adjusted *(hello trig!)*, and there's an obvious singularity and reduction in effectiveness as the detection distance approaches zero, but by then the player is likely steering straight into a wall.

A ray has one big advantage: it knows what it hit. Every hit gives us a **specific hit** result object, so a pillar can be followed from the moment it's first seen until it's behind you.

### Placement of content

For a surface, we can send a signal to stop and start a loop. For a pillar, we have an event to trigger a one-shot.
We can play the surface loop in 2D (non-spatialized) for audio. It doesn't need a place in the world to play from, unlike VFX. But we can't say the same for the pillars. The original system only took into account 'which side' the one-shot played. For this version, we would be placing the emitters in the world at the point of closest approach. This would allow the engine to do its thing with:

- **Doppler:** The pitch envelope would be accurate to the engine's settings for velocity-to-pitch.
- **Panning:** The location in the stereo field would be accurate.
- **Attenuation**: The amplitude envelope would follow the curves set in the engine.

### More measurements

For playing back effects in proportion to the size of a pillar, we need to know roughly how big it is. For the raycast approach, I used the idea of a fan, where rays spread out at intervals to estimate the width of each pillar. This data is not always going to be accurate, but it's possible to select between a small 'whip' sound for thin obstacles like cables and antennas, and large 'flutters' for wider obstacles.

![A grey stand-in pilot flies past a basalt column. A spread of amber rays sweeps across the column until rays on both sides slip past its edges.](width-fan-pillar.mp4)

*Measuring a pillar with rays. When rays on both sides find an edge, the object is narrow enough to be a pillar rather than a wall.*

![A stand-in pilot flies past a round pillar in the basalt canyon. A fan of amber rays from a point ahead of the pilot lands on the near side of the pillar, and white markers show its two edges. From above, a white circle is drawn through the hit points and matches the pillar. A table lists the sizes measured in game for pillars from 4 m to 40 m. Then the same fan on a six-sided column: one fan's hits fit a circle close to the column, but the next fan's three hits either side of a corner fit a circle twice its size.](kasa-fit.mp4)

*Fitting a circle through the hits. The fan only sees the near side, so its edges read about half this pillar, but a circle through the hit points finds the whole of it. On faceted rock the same fit can overshoot, and the game keeps the largest reading.*

![Seen from above, a small delta ship flies along a dashed path past a round pillar. A ray from a point ahead of the ship hits the pillar, then a fan of rays sweeps along the path: some hit the near side of the pillar, the rest pass it. A bracket between the two edges spans only part of the pillar. A dashed circle is fitted through the hit points and lands on the pillar's outline. Then six pillars from 4 m to 40 m, each with its small edge bracket and a fitted circle over its outline. Last, a six-sided column: three hits either side of a corner fit a circle far bigger than the column.](kasa-fit.mp4)

*Fitting a circle through the hits. The fan only sees the near side, so its edges read a third of a big pillar's width, but a circle through the hit points finds the whole pillar. On faceted rock the same fit can overshoot.*

## Now: listening to empty space

![Looking down into the canyon. Teal points hug the rock faces, a line of samples traces the pilot's predicted path, and short lines reach from it to a column.](hero-field.mp4)

*The distance field near the rock, and the path ahead read for clearance.*

Raycasts are cool and all, but I couldn't help but think raycast measurements were a bit umm.. manual. I thought back to some experiments I was doing with shaders using Signed Distance Fields (SDF) to create some great effects. Unreal already builds a global distance field for lighting: a volume where every point knows how far it is from the nearest surface. So I started thinking how I could use this data which is just sitting there in the renderer, including the empty space around the player, including the space they're about to fly into.

The obvious route is to read the field straight back from the GPU. The engine has a function for exactly that, but in UE 5.9 the GPU read inside it is commented out, and I wanted to find something which didn't hack engine code. So I found one way to do it is to use a GPU Niagara emitter. It samples the field on a 16 × 16 × 16 grid of points 4 m apart, a 64 m cube that travels with the player, and hands the samples back to the game every frame. Unpacking them costs about 0.05 ms.

![The distance field cube jungle. The teal boxes show sample points like a coarse voxel grid, where the value of the distance field is below some threshold.](field-voxels.mp4)

*What the game actually reads: one value every 4 m, like a coarse voxel copy of the canyon. The block snaps along with the player in 4 m steps.*

### Marching to the rock
To find a surface, the field version ray marches the same ring of directions the rays use: each step covers most of the distance the field says is clear, so a trace crosses open air in a few long strides and shortens them as it closes in on a surface.

![Seen from above, an illustration of ray marching to find surface boundaries.](ray-march.mp4)

*Ray marching through the field. Each circle is empty space the trace can cross safely, so it leaps 90% of the way across, keeping a margin because the coarse field can overestimate. Once it's within 1.5 m, it adds what's left.*

The first version I built had a bug. The grid moved itself along by half its own size every frame, so it ran away from the player. Then most of the marches through the field missed the surfaces. With points 4 m apart, the field never reads quite zero, indicating a boundary. Once those were fixed, the field was compared against rays over full laps. The two agreed on 96% of hits, and distances matched within 0.41 m at the median.

### Measuring field curvature

For the passing sounds, the field reads clearance along the path the player is about to fly. A pillar shows up as a dip in the values: clearance drops, then rises again on both sides. How sharply the field bends around the dip gives the obstacle's size.

![Short vertical lines drop from points along the pilot's predicted path to the nearby rock. A graph beside them dips where the path passes a column, and a small red speaker appears on the column at the lowest point.](clearance-dip.mp4)

*The predicted path, read for clearance. The dip in the graph is the pass, and the speaker goes on the rock at the lowest point.*

![Close on the dip, samples are taken just outside the rock surface and to either side of it. The radius they give is drawn next to the column's true outline.](curvature-size.mp4)

*Estimating size from how the field bends. The method assumes a round obstacle, so on a six-sided column the samples reach around its corners and the estimate comes out about half its true size.*

### Walking to the edges

Turns out that the approach was measuring the wrong thing. It works out how **sharply** the rock bends near the pass point, and that only matches an obstacle's width when the obstacle is **round**. The pillars in my Unreal level are round, but the column in these clips is six-sided formations. Run on exact distances, a hexagonal column read at about **half its true width** at every angle where a pass was found.

So I tried a different idea. Start beside the pass point and walk along the obstacle in 1 m steps, both ways. At every step, the field says where the nearest rock is. While you're beside the obstacle, that point slides along its face. Once you're past the edge, it gets stuck at the corner. The width is the distance between the two corners.

![Three views of a basalt column. From the side, a point beside the column's surface and a line along the path. From above, as the column fades to its outline, a row of steps runs past it and lines from each step drop to the nearest rock; the rock points slide along the faces and bunch up at two corners. From a three-quarter view, a bracket between the two corners sits against the column's true outline.](edge-width.mp4)

*Walking to the edges. Under each step the nearest rock slides along the face, then stops at the corner. The width is the distance between the corners.*

It isn't a clean win. Curvature only needs a few metres either side of the pass point, so it still works in a tight gap, like a spire with a wall right behind you. The walk has to get past the edge before something else becomes nearer, and in a gap like that it can't. So the game uses both. It walks to the edges first, and if other rock cuts the walk short, it falls back to the curvature fit.

![Two plan views side by side, curvature on the left and edge width on the right, of the same six-sided column turned three ways. The curvature circle comes out about half the column each time; the edge width bracket spans it. At one angle neither finds a pass. Last, a round spire with a wall behind the path: the edge walk stops at the wall, and the curvature fit sizes the spire. A table fills in the widths each method gives.](size-compare.mp4)

*The same column turned 15° and 30°: curvature reads about half its width, while walking to the edges reads close to it. Between about 2.5° and 10°, there's no pass at all. With a wall right behind the path, the walk is cut short, so the game uses the curvature fit.*

## What went wrong

The first pass detector heard things that weren't there: 6 to 8 false passes per lap. Open air at the edge of its 12 m range read as a dip, the edges of tunnel roofs read as obstacles overhead, and seven obstacles played twice. Shortening the range to 10 m, requiring the clearance to rise again on both sides of a dip, and matching each dip to the one before brought that to zero. A check that the dip was symmetrical rejected real pillars, so it came out.

The worst bug was the silent one, though. After an AI review, verification found that every pass voice in the field version had been cancelled before its peak, five out of five. Near a wall or the floor, the dip test stopped seeing the pillar as the player got close, so its sound was dropped. Each pass is now tracked by the point on the rock it came from, so the dip can disappear up close without the sound going with it.

The d-field has limits that makes my tests drip off it like Teflon. It has no idea which object is which. Arches overhead read as tunnel roof and triggered a false tunnel. D-field detected pillars feed the wall rush where the ray system doesn't. 

## Where it stands

![Over the shoulder of a grey stand-in pilot flying toward a basalt column. Amber rays fan across the column, short teal lines drop from the pilot's path to the rock, and a small red speaker sits on the column.](hero-both.mp4)

*Both ways of listening at once: rays on the pillar, and the field read along the path ahead.*

Over three laps flown by an autopilot, the field matched 3 of the 5 passes within its 10 m range, with either sizing method. The two it missed were 8.3 m and 9.9 m away, near the edge of its reach. The timing error per lap was 0.062 to 0.082 s, against a target of 0.08 s. The peak itself is meant to land a little after the player passes: it's timed to the camera, which trails the player by about 0.2 s, plus the time the sound takes to travel. I'd been measuring the field's sizes against the rays, but checking against the level's own geometry flipped that. The rays first read about half of each pillar's true width, off by 5.8 m at the median. Fitting a circle through the points where they hit fixed that: on a test course of round pillars from 4 m to 40 m, the rays now read every size within 2%. A circle fit assumes round rock too, though: on a six-sided column it can read anywhere from a third to five times the true width. Both field estimates came within about 2 m: 1.7 m walking to the edges, 1.8 m by curvature. The pillars in my level are round, which is where curvature does well. Walking to the edges is the one that holds up on faceted rock.

Each obstacle pass now drives its own **MetaSound** voice, shaped live from the obstacle's size, the player's speed and the miss distance, instead of picking a recorded 'whoosh' sound cue. The steady rush underneath is present throughout as our turbulence bed. It builds with speed and turning, **ducks inside tunnels**, and opens up from a muffled rumble over about two seconds as you leave one. The sweep of the opening low-pass works for water surfacing as it does for spatial openings. Since the sounds are basic shaped noise, the same d-field work that finds an obstacle can also measure it. Both versions came in under the cost I set at the start. In a standalone build, the d-field takes about 0.16 ms of CPU and 0.17 ms of GPU time per frame. The rays take about 0.18 ms of CPU and nothing on the GPU. I do reckon I can make this a little nicer with some gentle phase modulation and maybe some **natural wavetables**. But I wanted to let Claude cook on the patch just to see what it can do alone.

A **blend of the two approaches** is the next step: rays to tell what an object might be, and let the d-field do the space around it. I made some test courses using PCG to put the system through its paces, and had the model do some A/B. I wanted to know how both approaches differed, and since I didn't have to write my own tests any more, I could just sit back.

I also wanted to stress-test the pillar detection by lining up rows of small pillars in a **rib-like** arrangement. Here's what I found.

On its own, the field missed a 40 m pillar entirely, read big pillars about 30% small and caught 8 of 23 ribs. The rays caught all 23 ribs and read every pillar from 4 m up within 2%. I've held it back until the field-only version shows what it gives on its own.

Most of this post is measurement: laps flown by an autopilot, every pass checked against the rays, and a review that caught a bug nobody had heard. With agents doing the building and the checking, an idea I'd shelved became something I could test while eating perfectly healthy snacks.

## Harnessing MetaSounds and runtime synthesis

As an experimental improvement over the original system, which uses an array of pre-authored 'whoosh' assets for one-shot pillars, I wanted to try and lean into some live synthesis. Taking the data from the system, we can drive the following:

- **The point of passing**: Where the sound climaxes before the tail.
- **The length of lead-in**: How long it takes to build an approach.
- **The length of the tail**: How fast it fades.
- **The pitch envelope**: Driven by the size of the obstacle.
- **A sub layer**: Added under big pillars, with a slow flutter on the largest.
- **A tonal whip**: Added for thin obstacles.
- **A knock**: One for each rib, so a row of ribs plays as separate hits.

![A diagram of the sound patch. On the left, the game's numbers for one pass: size, miss distance, speed and a countdown to the pass. In the middle, pink and white noise run through filters into a mixer, then through a swell control and a soft clipper to the output. On the right, a frequency plot rises and falls, and a curve of the swell peaks at a red line marking closest approach. It plays twice: a large pillar with a low, steady swell, then a thin spire with a higher, shorter one that wobbles.](metasound-patch.mp4)

*The MetaSound patch. Behold. I spared you the hideous AI-blueprint work. Parameters from the system drive the patch to make every sound fit each pass.*

This covered the gaps in content. By shaping noise with filters, pitch and amplitude, it's possible to get some passable effects generated to fit the exact scenario. It just doesn't sound quite as good as actual sampled content. Perhaps there's room for more experimentation there with some granular synthesis and the like. I'll post my musings on that one day.

## In conclusion

It was fun to revisit something I'd built so long ago, and put Unreal's MCP through its paces in UE 5.9. I'm sure things will change significantly for UE 6. This idea would have sat on the shelf if it weren't for AI workflows. It was rewarding to see if a hypothesis worked, and for the most part it did. I think a hybrid approach is the right one, using a combination of distance fields and raycasts. I want to try and build more content for the system, and put it through some demanding courses to see where it breaks down.

As for the **MCP and Claude**? It had a tendency to retreat to code land and avoid anything in the editor. Surprisingly decent at creating a synthesiser patch, though. It's enough for a prototype, but what's going to be important into the future is retaining the user experience in synergy with the agent experience. I still want controls and tweak-ability on what it creates, and as of writing, there's little middle ground. It's either you go full delegation and be happy with the results, or expect to get a to-do list for the things it can't generate using human interfaces, along with an amusing estimate of time for you to do it.

It's worth noting that I used the official MCP as of 5.9 Preview. Given Tim's drive towards AI-first workflows, I expect significant evolution coming. I still fixed the spaghetti with reroute nodes. It's the little things.

### Prior Systems
When I pitched this system to Claude, it didn't have a reference point on driving a system this way. The ray 'whiskers' technique has been used on games in the 'Need for Speed' franchise, 'Spiderman' etc. I don't know the complexities of their exact implementation. There's a few threads around the [Unity Forums](https://discussions.unity.com/t/raycasting-whiskers-need-some-help/683091/2), too. I haven't seen this specific approach done yet, but there could be examples out there behind a paywall.
