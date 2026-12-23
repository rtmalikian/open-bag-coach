# Open Bag Coach

A free, open-source follow-along boxing bag workout you can run in any browser. No account, no punch trackers, no subscription.

Open `index.html` or visit the live page, prop your phone where you can see it, press Start, and follow the animated coach.

## The starter workout

- Warm-up: 5 minutes guided — walk + arm circles, shoulder rolls + torso turns, shadow 1-2, bounce + easy shadowboxing, light bag taps
- Round 1: 1-2 (Jab - Cross)
- Round 2: 1-2-3 (Jab - Cross - Lead Hook)
- Round 3: 1-1-2 (Double Jab - Cross)
- Round 4: 2-3-2 (Cross - Lead Hook - Cross)
- 1 minute rest between rounds
- Cooldown: 2 minutes guided — easy shadowboxing, chest opener, shoulder stretch, walk + breathe

Total: about 24 minutes. Keep power at 50-60% while learning form.

## Workout 2: Footwork

Open the live page with `?workout=2`, or tap **Workout 2 · Footwork**. Same shape (5-minute warm-up, 4 rounds, cooldown, about 24 minutes) at 40-50% power and Slow tempo by default, built around foot positioning:

- Warm-up: walk + arm circles, stance bounce, step in/out, pivot practice, light bag taps with step out
- Round 1: 1-2-Out (Jab - Cross - Step Out)
- Round 2: 1-1-2-Circle (Double Jab - Cross - Circle Left)
- Round 3: 1-2-3-Out (Jab - Cross - Lead Hook - Step Out)
- Round 4: 1-2-Slip-2-Out (Jab - Cross - Slip - Cross - Step Out)
- Cooldown includes a calf stretch for the footwork load

The stick-figure coach shows foot positioning two ways: the side-view legs step in on the jab, turn the rear heel on the cross, pivot the lead foot on the hook, bend at the knees on the slip, and step out rear-foot-first; and a top-down foot map under the coach shows both footprints (L lead, R rear) with arrows for every move, drawn over a gym-style floor cross (right = step in, left = step out, up = circle left). A FEET cue line under the coach states the foot instruction for the current punch. Say "workout two" or "workout one" to switch hands-free.

## The 10-workout program

Pick any workout from the selector, tap a progress chip, say "workout three" (up to "workout ten"), or use the Next workout button. Finishing a workout marks it done (saved in your browser), and the progress chips show where you are. Each workout keeps the same shape: 5-minute guided warm-up, 4 rounds of 3 minutes with 1 minute rests, guided cooldown, about 24 minutes.

1. **Starter** — 1-2, 1-2-3, 1-1-2, 2-3-2
2. **Footwork** — step out, circle left, slip, floor cross foot map
3. **Jab and Angles** — double jab, jab on the exit, slip between jabs, circle right
4. **Hooks and Pivots** — hook off the jab, pivot left to a new angle
5. **Uppercuts** — lead (5) and rear (6) uppercuts introduced light
6. **Defense First** — slip and roll under, answer with hook and cross
7. **Body Work** — body jab and body hook, level change with the knees
8. **Speed and Volume** — familiar combos, fast hands, light power
9. **Angles and Exits** — pivots, circles both ways, longer combos
10. **Full Combo** — graduation combos using every move in the program

## Features

- Animated coach that demonstrates each punch in the combo, including leg and foot positioning, plus a top-down foot map with footprint arrows
- Round timer with progress bar and 10-second warning beeps
- Newcomer guide (on by default, toggleable with the Newcomer guide button or by saying "guide on / guide off"): before the workout starts the voice explains your stance and every move in that workout (jab, cross, hook, and in Workout 2 slip, step out, circle left) with an on-screen list and a Skip guide button; during each rest it explains the next round's combo; and during rounds it calls each punch or move as it comes ("Jab", "Cross", "Hook", "Step out") so you know when to throw. Turning the guide off returns to coach-only voice (rounds, cues, countdowns)
- Voice callouts (browser speech synthesis) plus hands-free voice commands for training with gloves on: "pause", "resume", "next", "skip phase", "time", "slow / normal / fast", "reset", "voice on / off" (tap Enable voice commands and allow the microphone before putting gloves on)
- Glove backup: knuckle-tap the timer area to pause or resume, oversized buttons
- Tempo control: Slow, Normal, Fast
- Skip phase, pause, reset, fullscreen, space-bar control
- Screen wake lock where the browser supports it
- Works with any upright bag or heavy bag, with or without Bluetooth trackers

## Safety

General fitness information only, not medical advice. Use hand wraps and gloves, keep wrists straight, and return hands to guard after every punch. Stop if you feel dizzy, nauseous, chest pain, or sharp wrist or shoulder pain.

## Run locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## License

MIT. See `LICENSE`.

Author: Raphael Malikian (https://github.com/rtmalikian)
