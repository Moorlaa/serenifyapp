# Serenify frontend

React interface for the Serenify team project, combining p5.js animation, Web Audio and a conversational service. See the [project README](../README.md) for the hosted frontend, server configuration and verification scope.

## Structure

1. `App.jsx` coordinates Flow/Breathe modes, the text interaction and assistant opening/closing transitions.
2. `EvolutionaryVisualizer` runs the p5 scene. Tempo state controls particle motion; ambient presets control the palette. Four visual breathing presets use timed phases.
3. `useAudioEngine` manages ambient sources, gain/filter controls, stereo positioning and interaction tones selected from the current musical key.
4. `useChat` calls the Express service and updates the conversation, track selection, tempo and key state. Spotify playback uses an embedded player.

These controls use application state and model estimates, rather than analysis of Spotify's audio stream. The visual breathing presets and audio modulation currently have separate timing.

## Development

From this directory:

```sh
npm ci
```

Create `.env` with the public API address:

```dotenv
REACT_APP_API_URL=http://localhost:3001
```

Configure and start the server using the [project instructions](../README.md#run-locally), then run:

```sh
npm start
```

The frontend opens on port 3000. `npm run build` creates a production bundle. `npm test -- --watchAll=false` runs the existing interface smoke test, which mocks the visualizer; it does not verify browser audio or live model/Spotify requests. API credentials belong in the server configuration.

## Team

Alberto Bollino, Wilma Bertilsson and Matteo Orlandin. [Original team repository](https://github.com/Quentin50ino/music-therapy-app).
