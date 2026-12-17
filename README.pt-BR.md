# Exercitaí

[English](./README.md) · **Português**

## Sobre

Um cronômetro propõe um desafio físico ao fim de cada contagem. Concluir desafios rende experiência e eleva o nível do participante. Cookies guardam o progresso entre sessões.

## Capturas em diferentes dispositivos

![Exercitaí · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Exercitaí · Tablet](./docs/screenshots/tablet.jpg) | ![Exercitaí · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`src/contexts`](./src/contexts) | Contextos React coordenam contagem, escolha do desafio, experiência e atualização de nível. |
| [`src/pages/index.tsx`](./src/pages/index.tsx) | O Next.js lê os cookies de progresso no servidor e envia os valores à página. Os desafios estão em challenges.json. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/projeto-react-next-exercitai/blob/6c5b50628dcb0fe991acc7eaeb72d972e791327e/README.md)

## Como testar localmente

O projeto usa Next.js 10. Use Node.js 16 e Yarn Classic 1.22 para reproduzir o ambiente de desenvolvimento. Abra <http://localhost:3000> e inicie um ciclo de um minuto.

```sh
yarn install --frozen-lockfile
yarn dev
```
