# Code room

An ACLS, PALS and BLS simulator that runs in the browser and is designed for phones. It follows the AHA 2025 guidelines.

**Open it:** https://arqamsalam.github.io/Coderoom/

## What's inside

- **Codes:** lead real-time cardiac arrest and peri-arrest scenarios: VF, PEA and the Hs and Ts, bradycardia and pacing, unstable tachycardia, torsades, PALS cases and a random megacode. The team speaks, the monitor beeps and the clock keeps running. Each run ends with a score, your timeline against the ideal one, and post-ROSC care.
- **BLS outside the hospital:** mall, airplane, choking, infant, drowning, opioid overdose and commotio cordis, with hands-on CPR, pads, bag-mask and a talking AED.
- **Skills lab:**
  - Pulse and breathing check (the first 10 seconds)
  - Breathing recognition
  - Pad placement on 10 bodies
  - CPR rhythm trainer
  - Bag-mask ventilation
  - Equipment guide and kit quiz
- **Learn:** a mnemonic glossary with analogies, plus spaced-repetition flashcards.
- **Drills:** rhythm flash cards and dose drills.

Progress is saved in your browser (localStorage). No account is needed and no data leaves the device.

## Files

- `index.html`: the whole app in one file
- `vox/p/`: pre-generated natural voice packs (Kokoro TTS), one `.mp3` and `.json` index per scenario and voice. If a line is missing from the packs, the app falls back to the device's own speech voice.

## Disclaimer

This is an educational aid. It does not replace certified ACLS, PALS or BLS training or your institution's protocols. The mnemonics are memory aids; the AHA guideline text is the authority.
