# Ultraverse NFT World

A three-month front-end virtual internship. I took a static NFT marketplace
template and turned it into a React app driven by live API data, with loading,
empty and error states, accessible carousels and an automated test suite.

**[Live site](https://ultraverse-nft-world-ten.vercel.app/)** ·
**[Case study](https://www.mll-creativeeng.com/case-studies/ultraverse/)**

![The New Items carousel: NFT cards with creator avatars, prices, likes and live countdown timers](docs/ultraverse-new-items.jpg)

## About this project

This was a virtual internship. I received a brief, a design reference and a
starter template built with Create React App (the first five commits in this
repository's history are that template). I built each feature on its own
branch and merged it into `main`.

## What I built

- **Six sections driven by live data across four pages.** Hot Collections,
  New Items, Top Sellers, Explore, Author and Item Details each load from the
  marketplace's REST API instead of hard-coded markup.
- **Bad responses fail closed.** Each section checks the shape of the data
  before rendering it. A malformed response shows an error message instead of
  half-filled cards.
- **Every request has three outcomes.** Skeleton loaders while it loads, a
  message when there is nothing to show, and a clear error when the request
  fails. Screen readers hear a status message, and `aria-busy` marks the
  section while it loads.
- **Accessible carousels.** The Hot Collections and New Items carousels use
  real buttons with labels ("Previous collections", "Next collections") and a
  list structure that screen readers can count.
- **One clock per section.** `useItemClock` drives every countdown in a
  section from a single timer and stops ticking when no auction is still
  running, instead of one interval per card.
- **Explore sorting and paging.** Sorting by price or likes cancels the
  previous request with an `AbortController`, so a slow response can't
  overwrite a newer one. "Load more" reveals four cards at a time.
- **Scroll animations that respect `prefers-reduced-motion`.**

## Tests

93 tests across 7 suites, written with Jest and React Testing Library. They
cover loading, empty, error and malformed-data states for every API-driven
section, the countdown timers and the scroll-animation component.

```sh
npm test
```

## Run locally

```sh
npm ci
npm start
```

Open http://localhost:3000. The app reads from the internship's public API,
so no keys or configuration are needed.

## Built with

React 17 · React Router 6 · react-slick · AOS · Jest · React Testing Library

## Credits

The starter template and API were provided by the internship program. Images
come from Freepik, Giphy and Pexels (see `image-credits.txt`).
