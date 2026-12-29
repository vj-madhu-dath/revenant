# Revenant

A quest log for work you keep abandoning. It rewards coming back, not streaks.
It runs at <https://vj-madhu-dath.github.io/revenant/>.

![Three quests burning in front of a ruined abbey](assets/example.jpg)

- Each project is a fire with one next small step. You can keep three alight at first.
- Work earns experience by the minute, and the rate rises each time you return.
- Fires fade over a few days. A cold one gains a creature, and returning to it earns extra.
- Returns unlock abilities. Levels unlock relics, which are treats you choose yourself.

## Your data

Everything stays in your browser (`localStorage`). There is no account, server or
analytics, and the page's security policy stops its scripts making network requests.
Clearing the browser's site data deletes your quests, so use **Records → Save a copy**
now and then. **Restore a copy** opens that file in any browser.

## Run locally

Open `app/index.html` for the game, or `index.html` for the site around it. There is no build step and there are no dependencies.
A local copy and the website keep separate quests.

The numbers behind the game are at the top of the script in `app/index.html`, in `R`.
