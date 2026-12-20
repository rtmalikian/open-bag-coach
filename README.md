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

## Features

- Animated coach that demonstrates each punch in the combo
- Round timer with progress bar and 10-second warning beeps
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
