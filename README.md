# BioMarQ: Prodrome

**One test. Many diseases. Always doctor-approved.**

A hackathon prototype of a **doctor-in-the-loop lab report platform** with wearable-based early warning, built for the **Inara Hackathon** by a team of 4. I built all of the software and shared the design work.

In our internal testing it made communication between the lab, the doctor and the patient clearer. It has not been tested in a hospital.

> Prototype · Synthetic data only · Clinical decision support, not a diagnosis.

## The flow

1. A lab uploads results (CSV, messy CSV or a photo of a report).
2. Tests are **normalised** and rules flag abnormal values.
3. The same panel is **screened for several diseases**, starting with the doctor's suspected one.
4. A **trend engine** compares results with the patient's own history.
5. An **AI draft report** is generated, clearly badged as a draft.
6. The **doctor edits and approves** it and adds a treatment plan.
7. Only then does the **patient** see a plain-language report, and they can share their record with another doctor by QR or patient ID with OTP approval and a time limit.

## Early warning from wearables

Prodrome watches heart rate, HRV, SpO₂, skin temperature and motion against the person's own baseline, local population data and **real Chennai weather and air quality** (Open-Meteo). When something looks off it asks targeted questions and recommends seeing a doctor. Wearable data is simulated in the prototype.

## Safety rules built in

- Patients never see AI drafts, only approved reports.
- Report versions are append-only: AI draft → doctor edited → approved.
- Wording is always "suggests" or "consider", never "you have X".

## Tech

Next.js (App Router) · TypeScript · Tailwind CSS · shadcn/ui · Recharts · Zustand · Supabase (optional shared sync)

## Run it locally

```bash
npm install
cp .env.example .env.local   # optional: leave empty to run fully in the browser
npm run dev
```

Separate dashboards for **lab**, **doctor**, **patient** and **admin** roles.
