# Hunt the Sign

A class quiz game for *Medicine Walk* by Richard Wagamese. It keeps coming back to one choice from the novel: protect someone, or turn away.

- **Live game:** https://idontreallyknow-20.github.io/hunt-the-sign/
- **Solo version:** https://idontreallyknow-20.github.io/hunt-the-sign/solo/

![The Hunt the Sign join screen over a campfire in a moonlit valley](og-live.png)

## Live game

A host runs the questions on the big screen. Everyone else opens the page on a phone, types a name and joins. You can only join while a host has a game open, and the host screen needs a password.

- Timed questions, with lightning and double point rounds
- Three one-time powers: 50/50, 2x and peek
- Streaks, a leaderboard that moves after each question, and a podium at the end
- The line from the novel that backs up the answer
- A QR code on the host screen for joining

## Solo version

Twelve questions with no server: multiple choice, true or false, ordering, matching, spot the words, and two with no wrong answer. It also has a host mode with discussion questions for a projector.

## Files

| Path | What it is |
| --- | --- |
| `index.html`, `js/play.js` | The phone page |
| `host.html`, `js/host.js` | The host page (not indexed by search engines) |
| `js/net.js`, `js/config.js` | Calls to the game server |
| `solo/` | The solo version, which stands alone |

## Run it

There is no build step. Serve the parent folder, because some links start with `/hunt-the-sign/`:

```
cd ..
python3 -m http.server 8000
```

Then open http://localhost:8000/hunt-the-sign/solo/. On localhost the live game looks for a stand-in server on the same address, which is not in this repo. Add `?live` to the address to use the real one.

## Credits

Wagamese, Richard. *Medicine Walk*. McClelland & Stewart, 2014. Full sources and licences are on the [credits page](https://idontreallyknow-20.github.io/hunt-the-sign/credits.html).

Site made by [Joseph Leung](https://idontreallyknow-20.github.io). Made with AI assistance (Claude).
