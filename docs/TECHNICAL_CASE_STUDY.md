# Technical Case Study

## Context

We created Lumen Touch, an Android app that plays a small animation from the fingerprint sensor, the face camera or a spot you choose each time you unlock your phone.

## Goal

Reliable effects at unlock with a setup people can finish.

## Approach

Build the interface once in React and keep only what must be native in Java.

## Key decisions

- **Drawing on screen at unlock.** a Java layer listens for the unlock and draws the overlay, while settings and previews are React inside Capacitor.
- **Permissions without losing the user.** a guided setup explains each step and ends with an unlock test.
- **Consent before ads and analytics.** ads and analytics are gated on consent.

## Technology

| Layer | Technology |
|---|---|
| UI | React 19, TypeScript, TanStack Router, Vite, Tailwind CSS |
| Native | Capacitor, Java |
| Services | Google Play Billing, AdMob, Firebase, Supabase |
| Tests | Vitest, Playwright |
