# WebForge AI

![Build Status](https://img.shields.io/badge/status-hackathon-demo-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![Stack](https://img.shields.io/badge/stack-Next.js%20%7C%20React%20%7C%20TypeScript-black)

WebForge AI is an AI-native website builder and cloner for founders, marketers, and product teams who want to move from idea to launch-ready product experience quickly. The platform combines natural-language generation, website cloning, visual editing, and immersive UI patterns into a single end-to-end workflow.

## Project Overview

WebForge AI helps users describe a product, upload inspiration, or clone an existing website and transform it into a polished digital presence. The experience is powered by Next.js, React, TypeScript, Zustand, and Google Gemini, enabling rapid prototyping without sacrificing clarity or developer quality.

## Core Features

- Prompt-based landing page generation
- Website cloning and redesign workflows
- Visual editing with a guided editor experience
- Immersive 3D and motion-rich interfaces
- Fast iteration for startups, agency teams, and hackathon demos

## Screenshots

> Screenshots and demo assets can be placed in the assets/screenshots and assets/demo directories as the product evolves.

## Architecture

The platform follows a modern full-stack architecture:

- Frontend: Next.js App Router with React and TypeScript
- State management: Zustand for editor and project flows
- AI Layer: Gemini-based generation, search, and document analysis
- Data layer: local-first state plus optional future persistence
- Deployment: Vercel-ready build pipeline

## Installation

### Prerequisites

- Node.js 20+
- npm 10+
- Git

### Setup

```bash
git clone https://github.com/VenkataChandu-M/AI-Business-Website-Generator.git
cd AI-Business-Website-Generator
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
GEMINI_API_KEY=your_google_gemini_api_key_here
```

## Usage

Run the app locally:

```bash
npm run dev
```

Then open:

```text
http://localhost:3000
```

## Folder Structure

```text
src/
├── app/
├── components/
├── lib/
└── store/
```

## Roadmap

- MVP generation and cloning flows
- Production-ready auth and persistence
- Admin analytics and deployment automation
- Multi-tenant workspace support

## Contributors

- Dinesh Kumar

## License

This project is licensed under the MIT License.

## Acknowledgements

- Next.js
- React
- Google Gemini
- Tailwind CSS
- Three.js
