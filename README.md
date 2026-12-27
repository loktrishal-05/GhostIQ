# GhostIQ

**Live: https://ghost-iq-frontend.vercel.app**

> The live site is the frontend only. The landing page works and sign-in opens Internet Identity, but no backend is connected, so analyses are not saved and there is no history.

A web app that turns your own impressions of a chat ("they reply later", "I always text first") into a 0-100 "ghosting risk" score, keeps a history of past scores and shows some general advice.

It is a for-fun, rule-based score. It has not been tested against real conversations, so do not treat it as a prediction about a person.

Built and exported from [Caffeine](https://caffeine.ai): React + TypeScript frontend, Motoko backend for the Internet Computer.

## How the score works

You set six sliders from 0 to 100 and can paste one recent message. `src/frontend/src/utils/ghostAlgorithm.ts` computes a weighted sum:

| Input | Weight |
|---|---|
| Reply delay | 20% |
| Seen but ignored | 15% |
| Shorter messages | 15% |
| Who starts chats | 15% |
| Message sentiment | 15% |
| Tone change | 10% |
| Social media activity (higher lowers the score) | 10% |

- Sentiment is a word list, not a language model. It matches parts of words, so "know" counts as "no".
- A random change of up to 2 points is added, so the same input can give slightly different scores.
- 0-30 is Low, 31-60 Medium, 61-100 High.

## What works and what does not

| Part | State |
|---|---|
| Sign-in with Internet Identity | The live site opens the Internet Identity page; not tested past that point |
| Save, list and delete analyses, averages | In the code (`src/backend/main.mo`), limited to the signed-in user |
| Advisor chat | **Not AI.** It calls `getAIAdvice`, which the backend does not have, so it always falls back to a random prepared reply for your risk level. It does not read what you type |
| OpenAI integration | Planned only, see `spec.md` |
| Tests | None |

**Privacy:** the pasted message is saved with each analysis. The app does not encrypt it, although the landing page says "Encrypted on ICP". Do not paste anything private.

The landing page also says "AI-Powered" and "NLP engine". Both refer to the word list above.

## Run it

You need Node.js and pnpm.

```bash
pnpm install
cd src/frontend
pnpm typecheck
pnpm check
pnpm exec vite build
```

This builds the frontend only. Saving needs a deployed backend: `src/frontend/env.json` contains placeholders that Caffeine fills in. `build.sh` is Caffeine's own build script and expects the Motoko compiler at a fixed path on their machine.

## Layout

```
src/backend/main.mo           users, analyses, stats
src/backend/authorization/    roles (from Caffeine)
src/backend/http-outcalls/    HTTP helper, not used yet
src/frontend/src/pages/       landing, dashboard, analysis, history, profile
src/frontend/src/utils/       score and prepared advice
src/frontend/src/components/ui/   shadcn/ui components
spec.md                       plan for the AI advisor
```
