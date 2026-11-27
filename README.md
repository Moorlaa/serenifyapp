# Serenify

A Gemini-powered audiovisual web app exploring music, reflection and interactive visuals.

Serenify explores how a single browser interface can connect a chat response, a musical suggestion and a changing visual scene. It was developed as a student team project by **Alberto Bollino, Wilma Bertilsson and Matteo Orlandin**.

[Hosted frontend](https://music-therapy-app-246ba.web.app/) · [Original team repository](https://github.com/Quentin50ino/music-therapy-app)

![Serenify interface](assets/interface.jpg)

*The hosted application with its initial conversation and generative visual scene.*

## Interaction

- **Flow:** a p5.js particle scene responds to the application's mood, tempo and key state. Web Audio generates ambient sound and interaction effects.
- **Breathe:** a guided breathing scene replaces the main visualizer, with selectable breathing profiles and a changing sound envelope.
- **Burn Thoughts:** a text interaction combines an animated visual effect with suggested alternative phrasings. The server provides a fallback when the model is unavailable.
- **Music suggestions:** the server can look up a suggested track through Spotify and display an embedded player.

The frontend is built with React. A Node.js/Express server handles Gemini requests, optional Spotify lookup and response normalization. API credentials stay in the server configuration.

## Engineering verification

The React interface connects to a Node.js/Express service for Gemini requests, optional Spotify lookup and response normalization. Musical key and tempo state drive the visual scene and procedural sound.

On 27 November 2026, seven local assertions checked the server health endpoint, configuration handling, input validation, fallback response and route behavior using synthetic input. The hosted frontend also returned HTTP 200.

## Run locally

Install the client and server dependencies:

```sh
npm --prefix server ci
npm --prefix client ci
```

Create `server/.env` with your own configuration:

```dotenv
GEMINI_API_KEY=your_key_here
CLIENT_URL=http://localhost:3000
```

Optional server settings are `GEMINI_MODEL`, `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET`. Without a Gemini key, chat reports a configuration error; the text-reframing endpoint can still return its local fallback. Without Spotify credentials, track lookup is skipped.

Set `REACT_APP_API_URL=http://localhost:3001` in `client/.env`. Start the server from its own directory so that `dotenv` reads `server/.env`:

```sh
cd server
node index.js
```

In a second terminal, from the repository root:

```sh
npm --prefix client start
```

The interface opens at `http://localhost:3000`; the server listens on port 3001. Chat and reframing text are sent to the configured server, and model requests use Google's service. Use synthetic text when testing.

## Credits

Student team: Alberto Bollino, Wilma Bertilsson and Matteo Orlandin. The original team repository is linked above.
