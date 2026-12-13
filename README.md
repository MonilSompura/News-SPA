# News SPA

A React single-page app that shows top news headlines from India by category, using [NewsAPI](https://newsapi.org) and infinite scroll.

## Features

- A home page with general headlines and six category pages: Business, Entertainment, Health, Science, Sports and Technology.
- One React Router route per page: `/`, `/business`, `/entertainment`, `/health`, `/science`, `/sports`, `/technology`.
- Infinite scroll: each time you reach the bottom, 5 more articles load, until all results are shown.
- A thin loading bar at the top of the page shows request progress.
- Article cards show the image, title, description, publish date and author ("Unknown Author" if missing). A "Read More" button opens the full article in a new tab.
- A fixed Bootstrap navbar that collapses into a menu on small screens.
- The browser tab title shows the current category, e.g. `Sports - News SPA`.

## Tech stack

Versions as declared in `package.json`:

- React `^17.0.2` and React DOM `^17.0.2` (class components)
- React Router DOM `^5.2.0`
- react-scripts `^4.0.3` (Create React App)
- react-infinite-scroll-component `^6.1.0`
- react-top-loading-bar `^2.1.0`
- web-vitals `^1.1.2`
- Testing Library: jest-dom `^5.15.1`, react `^11.2.7`, user-event `^12.8.3`

Bootstrap 5.1.3 (CSS and JS) is loaded from the jsDelivr CDN in `public/index.html`, not installed through npm. News comes from the NewsAPI v2 `top-headlines` endpoint.

## Getting started

You need Node.js and npm. Node 16 is recommended. react-scripts 4 uses webpack 4, which stops with `ERR_OSSL_EVP_UNSUPPORTED` on Node 17 and later. On newer Node versions, run `export NODE_OPTIONS=--openssl-legacy-provider` first.

```bash
npm install
npm start        # dev server on http://localhost:3000
npm run build    # production build in build/
```

### NewsAPI key

The app needs a NewsAPI key, and the free Developer plan is enough for local use. Put your key in `.env.local`, which is git-ignored:

```text
REACT_APP_NEWS_API_KEY=your_key_here
```

The code doesn't read this variable yet, because the key is written inline in the two request URLs in `src/Components/News.js`. Replace that inline value with `${process.env.REACT_APP_NEWS_API_KEY}`, then restart `npm start`.

## Project structure

```text
public/
  index.html          page template; loads Bootstrap from a CDN
  manifest.json, robots.txt, logo192.png
src/
  index.js            renders <App />
  App.js              router, top loading bar, one <News> route per category
  Components/
    Navbar.js         fixed navbar with the category links
    News.js           fetches headlines from NewsAPI; infinite scroll
    NewsItem.js       card for one article
    Loading.js        spinner using loading.gif (not used)
  breaking-news.jpg   (not used)
  reportWebVitals.js, setupTests.js   Create React App defaults
```

## Limitations

- The country is fixed to India (`country=in`) and only top headlines are shown. There is no search and no choice of source or country.
- NewsAPI's free Developer plan accepts browser requests only from `localhost` and allows 100 requests a day. A deployed build won't load news on that plan. Every page visit and every scroll load counts as one request.
- There is no backend, so the browser sends the key with every request. Create React App also builds `REACT_APP_*` variables into the JavaScript bundle, so anyone using the app can read the key.
- There is no error handling. If a request fails (bad key, rate limit, network), no message appears and the page stays empty or goes blank.
- There are no tests, only the default `setupTests.js`.
- `News.js` imports `prop-types`, but `package.json` doesn't list it. It's only installed because other packages depend on it.
- Articles without an image fall back to a placeholder that loads from a third-party site over plain HTTP.
- Some leftovers remain from development: an unused spinner and image, commented-out Previous/Next buttons, and the default Create React App `manifest.json`, which points to icons that aren't in `public/`.
