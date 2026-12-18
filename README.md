# BenchVoice

BenchVoice is a voice-first lab notebook prototype for capturing experiment observations when your hands are busy. Speak or type a note, tag it as an observation, question, or decision, and keep a timestamped experiment timeline in your browser.

## Run it

Open `index.html` in a recent browser. Voice recognition is available in browsers that implement the Web Speech API (such as Chrome and Edge); typed notes work everywhere. Use the microphone button or press Space when the page itself has focus. Review recognized text before adding it to the log.

## Features

- Voice capture with a typed-note fallback
- Tags for observations, questions, and decisions
- Timestamped experiment timeline with local autosave
- Rename experiment, delete notes, and export log as JSON
- Responsive desktop and mobile layout

## Privacy

Notes are saved in this browser's local storage; the app has no backend. Browser speech-recognition services may process microphone audio outside the device. Use synthetic content for the demo, or type notes where that processing is not approved. Use **Clear this log** to remove notes from local browser storage.

## Demo scope

This prototype organizes observations. It does not interpret results, recommend protocols, or control lab equipment. The experiment name and note examples are placeholders.

## Built with

Vanilla HTML, CSS, and JavaScript. No build step is required.
