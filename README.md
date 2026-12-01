# KvantStat

Front end of a web service with statistics on Russian universities and institutes, shown on a map split by federal districts. It was made in the Kvantorium IT program.

## Features

- Interactive map of Russia by federal district (Center, North-West, Volga, Urals, Siberia, Far East, South, North Caucasus), with SVG components per district.
- Yandex Maps integration (`@pbe/react-yandex-maps`).
- Pages: institute map, institute page, login and registration, user profile, about us.
- Auth and data requests go through axios to a separate backend API (`auth/registration`, `auth/login`, `university/...`, `institute/...`). The backend is not in this repo.

## Tech stack

React 18, TypeScript, Redux Toolkit, React Router 6, React Bootstrap, axios, SCSS, Create React App.

## Getting started

Set the backend address in `.env`:

```
REACT_APP_API_URL=<backend url>
```

Then:

```
npm install
npm start      # dev server
npm run build  # production build
```

## Structure

```
src/
  api/          axios clients and API calls
  components/   header, footer, map, selectors
  pages/        Auth, Institute, InstituteMap, User, AboutUs
  router/       routes
  store/        Redux store
  styles/       scss and compiled css
  img/          images; main.py extracts SVG paths into JSON for the map
```
