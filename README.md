# Started Learning React (Practice & Mini-Projects Collection)

[![React](https://img.shields.io/badge/React-Mini%20Projects-61DAFB.svg?logo=react)](https://reactjs.org/)
[![Redux](https://img.shields.io/badge/State-Redux-764ABC.svg?logo=redux)](https://redux.js.org/)
[![React Router](https://img.shields.io/badge/Routing-React%20Router%20v4-CA4245.svg)](https://reactrouter.com/)

A curated monorepo of progressive **React**, **Redux**, **React Router**, and **Material-UI** learning projects and reference exercises—spanning vanilla DOM/HTML basics, component lifecycles, clocks, forms, to-do apps, Material-UI layouts, and full Redux-connected routing apps.

---

## Table of Contents

- [Project Context](#project-context)
- [Included Projects & Exercises](#included-projects--exercises)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Engineering Notes](#engineering-notes)

---

## Project Context

This repository tracks hands-on React learning milestones from first principles (`baby-steps`, `hello-world-react`) through Create React App fundamentals (`my-first-app`, `digital-and-analog-clock`), client-side routing (`learning-react-router`), UI libraries (`practicing-material-ui`), and Redux state management (`react-redux-example`, `React-Router-v4-with-redux`, `todo-list-react-redux`, `campus-recruitment-web-app`).

---

## Included Projects & Exercises

| Directory | Focus Area |
| --- | --- |
| `baby-steps/` & `hello-world-react/` | Initial JS/HTML & React setup |
| `first-project/` & `html-cheatsheet/` | Early Node/JS & HTML reference sheets |
| `my-first-app/` | Core React components: counters, events, forms, digital/analog clocks, logger |
| `digital-and-analog-clock/` | Dedicated clock component exercises |
| `learning-react-router/` | Multi-page React Router navigation (`about`, `contact`, `links`, `routes`) |
| `practicing-material-ui/` | Material-UI component styling & layout practice |
| `todo-list/` & `todo-list-react-redux/` | State-driven and Redux-backed To-Do apps (+ Express `server.js`) |
| `285 redux-01-start/` | Maximilian Schwarzmüller / Redux starter module |
| `react-redux-example/` & `React-Router-v4-with-redux/` | Combining Redux stores with React Router v4 navigation & history |
| `campus-recruitment-web-app/` | Full React starter application for campus recruitment |

---

## Project Structure

```text
Started-learning-react/
├── baby-steps/
├── campus-recruitment-web-app/
├── digital-and-analog-clock/
├── first-project/
├── hello-world-react/
├── html-cheatsheet/
├── learning-react-router/
├── my-first-app/
├── practicing-material-ui/
├── react-redux-example/
├── React-Router-v4-with-redux/
├── todo-list/
├── todo-list-react-redux/
└── 285 redux-01-start/
```

---

## Getting Started

Each CRA sub-project is standalone. Navigate into any project folder containing a `package.json`:

```bash
cd my-first-app
npm install
npm start
```

---

## Engineering Notes

- Most sub-projects use older Create React App (`react-scripts`) baselines; if running on Node 18+, set `NODE_OPTIONS=--openssl-legacy-provider` before `npm start`.
- `285 redux-01-start.zip` is also present alongside its extracted folder.
