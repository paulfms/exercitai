# Exercitaí

**English** · [Português](./README.pt-BR.md)

## About

A break timer offers a physical challenge when the countdown ends. Completing challenges earns experience and advances the user's level. Cookies retain progress between sessions.

## Screenshots across devices

![Exercitaí · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Exercitaí · Tablet](./docs/screenshots/tablet.jpg) | ![Exercitaí · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`src/contexts`](./src/contexts) | React contexts coordinate the countdown, challenge selection, experience, and level updates. |
| [`src/pages/index.tsx`](./src/pages/index.tsx) | Next.js reads progress cookies on the server and passes the values to the page. Challenge content lives in challenges.json. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-react-next-exercitai/blob/6c5b50628dcb0fe991acc7eaeb72d972e791327e/README.md)

## How to test locally

This project uses Next.js 10. Use Node.js 16 and Yarn Classic 1.22 to reproduce the development environment. Open <http://localhost:3000> and start a one-minute cycle.

```sh
yarn install --frozen-lockfile
yarn dev
```
