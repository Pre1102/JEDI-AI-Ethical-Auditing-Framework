# JEDI Code Compliance System

JEDI is an AI Ethical Auditing Framework built to evaluate machine learning models for fairness, transparency, reliability, and bias mitigation. It provides a user-friendly web interface to upload datasets, select model variables, and generate audit reports with charts and PDF export.

## Key Features

- CSV dataset upload and preview
- Target variable selection and sensitive attribute tagging
- Ethical audit dashboard with fairness metrics and bias detection
- Data visualization using Recharts
- PDF audit report export via jsPDF
- Express + Vite development server for fast local workflow

## Tech Stack

- React 19 + TypeScript
- Vite
- Tailwind CSS
- Express.js backend
- Google Gemini / GenAI integration hooks
- jsPDF + jspdf-autotable for report export
- PapaParse for CSV parsing

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm 10+ installed

### Install

1. Open a terminal in the project root:
   `c:\Projects\JEDI-main\JEDI-main`
2. Install dependencies:
   `npm install`

### Environment

Copy `.env.example` to `.env` and configure the required values:

```bash
cp .env.example .env
```

Set values in `.env`:

```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
APP_URL="YOUR_APP_URL"
```

> `GEMINI_API_KEY` is used for Gemini AI/GenAI calls if integrated. `APP_URL` is the app deployment URL for runtime references.

### Run Locally

Start the development server:

```bash
npm run dev
```

Open the app in your browser at:

```text
http://localhost:3000
```

### Build for Production

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Project Structure

- `src/` - React application source files
  - `App.tsx` - main application UI, upload flow, dashboard view, export logic
  - `components/UI.tsx` - reusable UI components
  - `lib/utils.ts` - shared utility helpers
  - `services/geminiService.ts` - audit service and mock evaluation logic
- `server.ts` - Express server with Vite middleware for development
- `index.html` - application HTML template
- `package.json` - dependencies and scripts
- `metadata.json` - app metadata and description
- `.env.example` - example environment variables

## Usage

1. Upload a CSV dataset using the file picker.
2. Choose the target variable for model evaluation.
3. Select one or more sensitive attributes for fairness analysis.
4. Run the audit and review results in the dashboard.
5. Export the audit report as a PDF.

## Notes

- The current `performEthicalAudit` implementation in `src/services/geminiService.ts` returns mock results for demonstration.
- Replace the mock logic with a real AI audit integration or model evaluation pipeline as needed.
- `server.ts` serves the app locally on port `3000` and uses Vite middleware in development.

## API

- `GET /api/health` — returns `{ status: "ok" }`

## Troubleshooting

- If the app fails to start, ensure `node_modules` are installed with `npm install`.
- Confirm `.env` contains valid `GEMINI_API_KEY` and `APP_URL` values.
- Use `npm run lint` to validate TypeScript compilation.

## License

This project is provided as-is for AI ethics auditing and compliance prototyping.
