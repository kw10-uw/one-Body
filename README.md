# One Body 🕺

Everyone controls **one part of the same floppy guy**. One of you is the left leg. Someone else is the right arm. Bob has to walk, climb, jump, carry a cake and dunk a basketball — and nobody is in charge.

The TV shows Bob. Your phone is your body part.

## How to play
1. Open the GitHub Pages link on a laptop plugged into the TV and press **📺 Host**.
2. Everyone scans the QR code. 2–6 players control Bob; players 7–10 become **Gremlins** 😈 who sabotage him.
3. Each level you get a (new) body part. Drag the joystick to point your limb, and use your button:
   - **Arms** — GRAB: hold on to walls, bars, the cake, the ball
   - **Legs** — PUSH: stomp. **Both legs PUSH at the same moment = JUMP**
   - **Head** — SHOUT: power boost for the whole body
   - **Core** — lean the body, BRACE to snap upright

**Host keys:** `Space` = start / skip, `M` = music. Buttons bottom-right: music, coach voice, name tags, fullscreen.

## Levels
Baby Steps · Stairway to Heaven · Mind the Gap · Pose Party · Cake Delivery · Monkey Bars · Slam Dunk · The Summit
Every level hides a secret ⭐.

**Tip for monkey bars:** point the *holding* arm backwards to swing the body forward, then grab with the other hand.

## Crazy modifiers
Moon Gravity · Ice Rink · Windy · Big Head Mode · Noodle Arms · Body Swap · Mirror World · Disco Fever

## Tech
One `index.html`, no build step, hand-written ragdoll physics. Phones connect to the TV peer-to-peer over WebRTC ([PeerJS](https://peerjs.com)).
To test alone: add `?local` to the URL and open the host and players as tabs in one browser.
