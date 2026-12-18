# Contributing to FreAI

Thanks for helping make AI free and local for everyone! 🎉

## Ways to help
- 🐛 **Report bugs** — open an issue with steps to reproduce, your OS, and GPU (if any).
- 💡 **Suggest features** — open an issue describing the problem it solves.
- 🧑‍💻 **Write code** — pick an item from the [roadmap](README.md#-roadmap--good-first-issues).
- 🌍 **Translate** — help make the UI available in more languages.
- 📝 **Improve docs** — typos, clearer guides, screenshots.

## Dev setup
```bash
git clone https://github.com/<your-username>/Fre.AI.git
cd Fre.AI
docker compose up -d
```
The UI is `web/index.html` (plain HTML + vanilla JS, no build step). Edit it and refresh `http://localhost:8080`.

## Pull request checklist
- [ ] One feature or fix per PR
- [ ] Keep it dependency-free (no frameworks or build tools in `web/`)
- [ ] Tested in a browser against the local engine
- [ ] Screenshot or short clip for UI changes
- [ ] Never commit API keys or model files

## Before you start something big
Open an issue first so we can agree on the approach — it saves everyone time.

## Code of conduct
Be kind, be constructive, assume good intent. Harassment of any kind isn't tolerated.
