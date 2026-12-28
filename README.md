# Aurelix AI

A demo website for spotting health risks earlier in people with diabetes, with one portal for patients and one for doctors. Our team took **3rd place at MIT Hacking Medicine Malaysia 2026** with Aurelix.

> **This is a front-end demo, not a medical device.** The patients are fictional, the AI results come from simulated rules, and the evaluation figures are synthetic. No trained model runs in this repository.

**[Open the live demo](https://mit-medicine-hackathon-l5ne.vercel.app)**

## What you can explore

**Patient portal:** dashboard, health timeline, AI insights, eye screening, kidney health, care plan and appointments.

**Doctor portal:** command center, triage queue, patient registry, retinal screening, kidney intelligence, decision support, and reports with an audit log.

The demo covers three connected areas: diabetes, diabetic retinopathy (eye damage) and chronic kidney disease. Each AI result is presented as something for a doctor to review, not as a diagnosis.

## Run it

You need [Bun](https://bun.sh). No API key is needed.

```sh
bun install
bun run dev
```

Then open http://localhost:3000.

## Built with

React, TypeScript, Vite, Tailwind CSS, React Router and Recharts. The website was made with Google AI Studio.

## Where to look in the code

| Path | Contents |
| --- | --- |
| `src/services/simulatedAiEngine.ts` | The rules behind the simulated risk results |
| `src/data/patients.ts` | The fictional patients |
| `src/pages/patient/` and `src/pages/doctor/` | The two portals |

## Team

Aurelix was a team project.

- **Faizan** ([@faizan200991](https://github.com/faizan200991)): committed the demo website
- **Salma Putri Insani** ([@salmaputriinsani-alt](https://github.com/salmaputriinsani-alt)): led AI research and data science, including a CNN for retinal images. That model is not in this repository.
