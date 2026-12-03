# Serenify

An audiovisual web app using Gemini to explore music, reflection and interactive visuals.

Serenify explores how a single browser interface can connect a chat response, a musical suggestion and a changing visual scene. It was developed as a student team project by **Alberto Bollino, Wilma Bertilsson and Matteo Orlandin**.

[Hosted frontend](https://music-therapy-app-246ba.web.app/) · [Original team repository](https://github.com/Quentin50ino/music-therapy-app)

![Serenify interface](assets/interface.jpg)

*The hosted application with its initial conversation and generative visual scene.*

## My contribution

I integrated Gemini into Serenify's chat and text reframing features. I added a flow that generates alternative perspectives on a negative thought, lets the user choose one, and displays that choice in the visual scene. I also configured the assistant's functions and response behavior.

## Interaction

1. **Flow:** tempo state controls a p5.js particle scene, while ambient presets select its palette. Web Audio generates ambient sound and scale based interaction tones.
2. **Breathe:** a guided scene replaces the main visualizer, with selectable visual breathing profiles and an ambient audio layer.
3. **Burn Thoughts:** a text interaction combines an animated visual effect with suggested alternative phrasings. The server provides a fallback when the model is unavailable.
4. **Music suggestions:** the server can look up a suggested track through Spotify and display an embedded player.

The frontend is built with React. A Node.js/Express server handles Gemini requests, optional Spotify lookup and response normalization. API credentials stay in the server configuration.

## Engineering verification

React coordinates the interaction flow while p5.js runs the visual scene and Web Audio generates sound. The tempo suggested by the model controls particle motion; the musical key selects notes for tones triggered by particles. Ambient presets control the visual palette.

The assistant has explicit opening and closing states, with pending transition timers cancelled as the interaction changes. The Node.js/Express service connects Gemini responses to optional Spotify lookup, normalizes suggested alternative phrasings and supplies a local fallback for that endpoint.

On 27 November 2026, seven local assertions checked health, configuration handling, empty input rejection, fallback response and route behavior using synthetic input without provider credentials. The hosted frontend also returned HTTP 200.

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
