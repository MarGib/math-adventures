# Matematyczna Przygoda

A browser game for practising addition, subtraction, multiplication and division. The app is in Polish.

**Zagraj / Play:** https://margib.github.io/math-adventures/

![Start screen of Matematyczna Przygoda](docs/screenshot.png)

*Gra do ćwiczenia czterech działań: trzy zakresy liczb, trening bez czasu albo gra na czas, wyniki i rankingi. Można grać bez konta.*

## Features

- Single operations or a mix of them
- Three number ranges: 0–100, 0–500 and 0–1000
- Untimed practice, or rounds of 1, 3, 5 or 10 minutes
- A mini-lesson for each operation
- Guest play, with results kept on the device
- Optional account with online rankings, including by school, class and city

## Built with

Plain HTML, CSS and JavaScript with no build step. Accounts and rankings use [Supabase](https://supabase.com) (PostgreSQL with row-level security).

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. Without a `config.js` file the game runs in local mode. To connect your own Supabase project, copy `config.example.js` to `config.js` and fill in the values. Database migrations are described in [supabase/README.md](supabase/README.md) (Polish).

## Deployment

Every push to `main` publishes the site to GitHub Pages through GitHub Actions.

## License

[MIT](LICENSE)
