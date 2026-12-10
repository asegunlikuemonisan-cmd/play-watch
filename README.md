# play-watch


<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Play & Watch</title>
  <link rel="stylesheet" href="./static/style.css">
</head>
<body>
  <main class="page">
    <header class="topbar">
      <a class="brand" href="./">
        <img
          class="logo"
          src="https://ik.imagekit.io/cleverlearning/icon.svg"
          alt=""
        >
        <span>Play<span class="brand-accent">&amp;</span>Watch</span>
      </a>
    </header>

    <section class="hero">
      <div class="eyebrow">YOUR ENTERTAINMENT, ONE PLACE</div>
      <h1>What are you<br>in the mood for?</h1>

      <form id="request-form" class="search-card">
        <div class="input-row">
          <span class="search-icon">⌕</span>
          <input
            id="request"
            placeholder="Watch nature videos on YouTube"
            required
          >
          <button type="submit">Find it →</button>
        </div>
      </form>

      <p id="message" class="message" aria-live="polite"></p>
    </section>
  </main>

  <script>
    const platformUrls = {
      youtube: "https://www.youtube.com/results?search_query=",
      twitch: "https://www.twitch.tv/search?term=",
      steam: "https://store.steampowered.com/search/?term=",
      "itch.io": "https://itch.io/search?q=",
      roblox: "https://www.roblox.com/discover/?Keyword="
    };

    document
      .getElementById("request-form")
      .addEventListener("submit", (event) => {
        event.preventEvent();
        const text = document
          .getElementById("request")
          .value
          .trim();

        const words = text.split(/\s+/);
        const action = words.shift()?.toLowerCase();

        if (!["play", "watch"].includes(action)) {
          document.getElementById("message").textContent =
            "Start with “play” or “watch”.";
          return;
        }

        let platform = null;
        let queryWords = words;
        const onIndex = queryWords.findIndex(
          (word) => word.toLowerCase() === "on"
        );

        if (onIndex >= 0) {
          platform = queryWords[onIndex + 1]?.toLower().replace(".", ".");
          queryWords = queryWords.slice(0, onIndex);
        }

        const query = queryWords.join(" ").trim();
        if (!query) {
          document.getElementById("message").textContent =
            "Tell me what you want.";
          return;
        }

        const baseUrl = platform && platformUrls[platform]
          ? platformUrls[platform]
          : "https://www.google.com/search?q=";

        const searchQuery = platform && platformUrls[platform]
          ? query
          : `${action} ${query}${platform ? " on " + platform : ""}`;

        window.open(
          baseUrl + encodeURIComponent(searchQuery),
          "_blank",
          "noopener,noreferrer"

          :root {
  color-scheme: dark;
  font-family: Inter, system-ui, sans-serif;
  background: #100d1c;
  color: #f8f6ff;
}

* {
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  margin: 0;
  background:
    radial-gradient(circle at 12% 78%, rgba(182, 154, 255, 0.09) 0 2px, transparent 3px),
    radial-gradient(circle at 88% 18%, rgba(182, 154, 255, 0.12) 0 2px, transparent 3px),
    radial-gradient(circle at 50% 25%, #492c7955, transparent 48%),
    #100d1c;
}

body::before,
body::after {
  content: "";
  position: fixed;
  z-index: -1;
  border-radius: 50%;
  pointer-events: none;
}

body::before {
  width: 760px;
  height: 760px;
  left: -430px;
  top: 20%;
  border: 1px solid rgba(182, 154, 255, 0.13);
  box-shadow:
    0 0 0 55px rgba(182, 154, 255, 0.025),
    0 0 0 110px rgba(182, 154, 255, 0.018);
}

body::after {
  width: 520px;
  height: 520px;
  right: -300px;
  top: -160px;
  border: 1px solid rgba(182, 154, 255, 0.12);
  box-shadow:
    0 0 0 48px rgba(182, 154, 255, 0.022),
    0 0 0 96px rgba(182, 154, 255, 0.015);
}

.page {
  width: min(1120px, calc(100% - 40px));
  min-height: 100vh;
  margin: auto;
  display: flex;
  flex-direction: column;
}

.topbar {
  height: 88px;
  display: flex;
  align-items: center;
  border-bottom: 1px solid #ffffff12;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 11px;
  color: #fff;
  text-decoration: none;
  font-size: 19px;
  font-weight: 750;
}

.logo {
  width: 36px;
  height: 36px;
  object-fit: contain;
}

.brand-accent {
  color: #b69aff;
  margin: 0 2px;
}

.hero {
  width: min(760px, 100%);
  margin: auto;
  padding: 90px 0 110px;
  text-align: center;
}

.eyebrow {
  color: #c1a8ff;
  font-size: 12px;
  font-weight: 750;
  letter-spacing: 2px;
}

h1 {
  margin: 22px 0 16px;
  font-size: clamp(44px, 8vw, 76px);
  line-height: 1.02;
  letter-spacing: -4px;
}

.search-card {
  margin-top: 40px;
  padding: 12px;
  border: 1px solid #ffffff20;
  border-radius: 18px;
  background: #201b2d;
  box-shadow: 0 18px 70px #00000040;
  text-align: left;
}

.input-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.search-icon {
  padding-left: 8px;
  color: #b69aff;
  font-size: 30px;
}

input {
  min-width: 0;
  flex: 1;
  padding: 15px 4px;
  border: 0;
  outline: 0;
  background: transparent;
  color: #fff;
  font: inherit;
  font-size: 15px;
}

input::placeholder {
  color: #817a91;
}

button {
  padding: 14px 19px;
  border: 0;
  border-radius: 11px;
  background: linear-gradient(135deg, #a787ff, #7955e8);
  color: white;
  font: inherit;
  font-weight: 700;
  cursor: pointer;
}

button:hover {
  filter: brightness(1.12);
}

.message {
  min-height: 24px;
  margin: 18px 0 0;
  color: #c9c2d6;
}

footer {
  padding: 22px 0;
  border-top: 1px solid #ffffff12;
  color: #817a91;
  font-size: 12px;
  text-align: center;
}

@media (max-width: 560px) {
  .page {
    width: min(100% - 28px, 1120px);
  }

  .topbar {
    height: 72px;
  }

  .hero {
    padding: 75px 0;
  }

  h1 {
    letter-spacing: -2.5px;
  }

  .input-row {
    flex-wrap: wrap;
  }

  input {
    flex-basis: calc(100% - 55px);
  }

  button {
    width: 100%;
  }
}
        );
      });
  </script>
</body>
</html>
