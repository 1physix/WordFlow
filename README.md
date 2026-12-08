# WordFlow

Push-to-talk dictation for macOS. Hold a hotkey, speak, release, and your words are typed into whatever app you're using.

Speech recognition runs **locally** on Apple Silicon using OpenAI's Whisper model through MLX. There are no API keys, no cloud calls and no per-use cost.

<!-- TODO: add a short demo GIF here -->

## How it works

1. A `pynput` listener tracks **Right ⌘** and **]**. `update_recording()` compares the state the keys ask for with the current state, so recording starts and stops exactly once per press.
2. While both keys are held, a `sounddevice.InputStream` callback appends each audio block (a copy) to a list.
3. On release, the blocks are joined into one array and flattened to 1D. Recordings shorter than 0.5 s are ignored.
4. The audio is resampled from 48 kHz (the mic's native rate) to 16 kHz (what Whisper expects) using SciPy.
5. `mlx-whisper` transcribes the array directly from memory. No audio file is written.
6. The text is typed at the cursor with `pynput`'s keyboard controller.

## Requirements

- macOS on Apple Silicon (MLX requires it)
- Python 3.12 <!-- TODO: confirm with `python --version` inside your venv -->
- macOS permissions for the app you launch Python from (Terminal or VS Code): Microphone, Input Monitoring (to see the hotkeys) and Accessibility (to type the text) <!-- TODO: check these names and menus against System Settings on your machine -->

## Install and run

```bash
git clone https://github.com/1physix/WordFlow.git
cd WordFlow
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python main.py
```

The first run downloads the Whisper model from Hugging Face. Wait for `Model ready...` before dictating.

## Usage

| Action | Keys |
| --- | --- |
| Record | Hold **Right ⌘ + ]** |
| Stop and transcribe | Release either key |
| Quit | **Right ⌘ + §** |

The text is typed into the app you're focused on, so click into a text field first. Very short recordings (under 0.5 s) are skipped.

## Testing

Self-recorded test with a heater fan running in the background: 7 passages, 800 words, 5 substitution errors and no deletions or insertions, about **0.63% word error rate**. <!-- TODO: add how you normalised the text (case, punctuation) -->

This is a small sample and one speaker's voice. Treat it as indicative, not as a benchmark.

## Design decisions

- **`InputStream`, not `sd.rec()`.** `sd.rec()` needs the number of samples up front. With push-to-talk the length isn't known until the keys are released.
- **Copy each block.** PortAudio reuses one buffer and overwrites it for every chunk. Appending `indata` directly stored the same memory many times, so every block ended up holding the last, silent chunk, and Whisper answered "Thank you." to a 5 second sentence. Appending `indata.copy()` fixed it.
- **Resample to 16 kHz.** The mic records at 48 kHz. Passing it unchanged gave garbled transcripts.
- **Push-to-talk, not toggle.** The two keys sit close together and there is no state to get stuck.
- **Type the text, don't paste it.** Typing leaves the clipboard alone.
- **Warm the model at startup.** `transcribe()` caches the model after its first call, so a dummy one-second silent clip runs at launch and the first real dictation isn't slow.
- **Model.** I tried `whisper-large-v3`, `whisper-large-v3-turbo` and `whisper-turbo`, and chose `whisper-turbo` as the fastest with comparable accuracy.

## Known limitations

- Key presses are ignored while a transcription is running, because it runs on the keyboard listener's thread.
- Hotkeys and the minimum clip length are hard-coded.
- Right ⌘ + ] still reaches the focused app, because `pynput` only listens and doesn't block keys.
- Status messages appear only in the terminal.
- macOS on Apple Silicon only.

## Roadmap

- Custom vocabulary list to correct names and commonly misheard words
- Menu bar status icon (idle, recording, transcribing)
- Run transcription on a separate thread
- Settings file for hotkeys and thresholds

## Credits

- [Whisper](https://github.com/openai/whisper) by OpenAI
- [MLX](https://github.com/ml-explore/mlx) and `mlx-whisper` by Apple
- `sounddevice`, `pynput`, NumPy and SciPy
