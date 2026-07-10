# Skill Discovery Assessment

A bilingual (Arabic/English) interactive skill-discovery quiz built with **Next.js 15** (App Router), **TypeScript**, and **Tailwind CSS**.

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
app/
  layout.tsx        # Root layout, fonts, metadata
  page.tsx           # Renders the SkillAssessment component
  globals.css         # Tailwind directives + custom animations/fonts
components/
  SkillAssessment.tsx # The full quiz component (client component)
```

## Build

```bash
npm run build
npm start
```

## Deploy

This project is ready to deploy to [Vercel](https://vercel.com) with zero configuration — just import the repo and deploy.
