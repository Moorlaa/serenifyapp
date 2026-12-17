# Serenify

A listener writes a thought, sees a few ways to express it and picks the words that stay on screen. We built Serenify as a student team project combining conversation, music and interactive visuals.

[**View the project slide**](docs/Serenify.pdf) · [Hosted interface](https://music-therapy-app-246ba.web.app/) · [Team repository](https://github.com/Quentin50ino/music-therapy-app)

![Serenify interface](assets/interface.jpg)

## My contribution

I integrated Gemini into the chat, configured the assistant's behavior and built the interaction that lets a listener choose an alternative phrasing and see it in the scene.

## Interaction

The tempo changes how the particles move. The key determines the notes they play. A listener can switch to a guided breathing scene or explore a suggested track through the embedded player.

## Engineering verification

The frontend uses React, p5.js and Web Audio. A Node.js and Express service handles model requests and optional Spotify lookup. The reframing feature has a local fallback when the model is unavailable.

Seven local checks covered configuration, input handling, fallback behavior and server routes.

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

Optional server settings are `GEMINI_MODEL`, `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET`. Without a Gemini key, chat reports a configuration error; the text reframing endpoint can still return its local fallback. Without Spotify credentials, track lookup is skipped.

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
