<div align="center">

<img src="./assets/hero.svg" width="100%" alt="AI Chatbot Workspace"/>

<a href="https://github.com/chilkotikartik/botkarzo"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=800&color=00FF9C&center=true&vCenter=true&width=780&height=42&lines=AI%20Chatbot%20Workspace%20%E2%80%94%20Next.js%20%C2%B7%20TypeScript%20%C2%B7%20Tailwind%20CSS%3BCustomizable%20Next.js%20AI%20chatbot%20powered%20by%20Vercel%20AI%20SDK%20and%20shadcn/ui%3BClean%20Architecture%20%C2%B7%20Automated%20Setup%20%C2%B7%20Production%20Ready" alt="AI Chatbot Workspace animated summary"/></a>

<img src="https://img.shields.io/badge/Next.js-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Next.js"/> <img src="https://img.shields.io/badge/TypeScript-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="TypeScript"/> <img src="https://img.shields.io/badge/Tailwind%20CSS-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Tailwind CSS"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

<a href="https://chat.kartikchil.com/">
  <img alt="Kartik Chilkoti AI Chatbot – Next.js 14 + Vercel AI SDK" src="app/(chat)/opengraph-image.png">
  <h1 align="center">🤖 Kartik Chilkoti AI Chatbot</h1>
</a>

<p align="center">
  A fully customizable, open-source AI chatbot built with <strong>Next.js 14</strong>, <strong>Vercel AI SDK</strong>, and <strong>shadcn/ui</strong>. <br/>
  Designed by <strong>Kartik Chilkoti</strong> to empower smart conversations, experimentation, and learning.
</p>

<p align="center">
  <a href="https://chat.kartikchil.com"><strong>Live Demo</strong></a> ·
  <a href="https://sdk.vercel.ai/docs"><strong>AI SDK Docs</strong></a> ·
  <a href="#features"><strong>Features</strong></a> ·
  <a href="#local-setup"><strong>Local Setup</strong></a>
</p>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Features

- **Next.js 14 App Router**
- Uses React Server Components and Server Actions
- Fast, modern navigation & performance
- **AI SDK by Vercel**
- Unified interface for multiple LLMs (xAI, OpenAI, Anthropic, etc.)
- Custom hooks for chat UIs and dynamic interactions
- **shadcn/ui + Tailwind CSS**
- Clean, accessible UI with beautiful component design
- **Auth.js**
- Simple and secure authentication
- **Data Persistence**
- Chat history stored in NeonDB
- File storage via Vercel Blob

<img src="./assets/divider.svg" width="100%" alt=""/>

## Model Providers

Default: `xAI Grok-2-1212`  
Easily switch to:

- OpenAI (GPT-4/3.5)
- Anthropic (Claude)
- Cohere
- Fireworks
- [All supported providers](https://sdk.vercel.ai/providers/ai-sdk-providers)


## Local Setup


### 1. Clone the Repository

```bash
git clone https://github.com/your-username/kartik-chatbot.git
cd kartik-chatbot
````

### 2. Install Dependencies

```bash
pnpm install
```

> Or use `npm install` / `yarn install`

### 3. Setup Environment

```bash
cp .env.example .env
```

Fill in required values (e.g., API keys, secrets).

### 4. Start Development Server

```bash
pnpm dev
```

Your chatbot will be running at [http://localhost:3000](http://localhost:3000)

<img src="./assets/divider.svg" width="100%" alt=""/>

## Environment Variables

Refer to `.env.example` for variables like:

* `AUTH_SECRET`
* `OPENAI_API_KEY` / `ANTHROPIC_API_KEY`
* `DATABASE_URL` (Neon/Postgres)

Do **not** commit `.env` publicly.

<img src="./assets/divider.svg" width="100%" alt=""/>

## Folder Structure

```
/app              → Pages & routes (Next.js App Router)
/components       → UI components (shadcn/ui)
/lib              → Auth, AI SDK config, utils
/public           → Static assets
/styles           → Tailwind & global styles
.env.example      → Sample environment variables
```

<img src="./assets/divider.svg" width="100%" alt=""/>

## Customization Ideas

* Add voice input/output
* Build multi-user dashboard
* Fine-tune welcome prompts
* Integrate image generation or code tools
* Add dark/light mode toggle

<img src="./assets/divider.svg" width="100%" alt=""/>

## License

MIT — Feel free to use, remix, and share.
Built with ❤️ by [Kartik Chilkoti](https://github.com/chilkotikartik)

<img src="./assets/divider.svg" width="100%" alt=""/>

> For any feature ideas, feedback, or collaboration, feel free to connect on [LinkedIn](https://linkedin.com/in/kartikchilkoti)

```

---

Let me know if you'd like a version with:
- Dark mode switch
- Custom avatar setup
- Hindi + English language toggler
- More advanced chatbot examples

I can adjust the README or even write code for it.
```

<div align="center">

<img src="./assets/divider.svg" width="100%" alt=""/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A0E14,50:00B4FF,100:00FF9C&height=115&section=footer&text=AI%20CHATBOT%20WORKSPACE%20%C2%B7%20KARTIK%20CHILKOTI&fontSize=16&fontColor=E2E8F0&fontAlignY=70&animation=fadeIn" width="100%" alt="Footer"/>

</div>
