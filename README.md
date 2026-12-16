<div align="center">

<img src="assets/branding/app-icon.webp" alt="Lumen Touch: Unlock Effects icon" width="110" />

# Lumen Touch: Unlock Effects

**An Android app we created that plays an animated effect on screen when the phone is unlocked.**

**Android**<br/>
React · TypeScript · Capacitor · Java

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?logo=capacitor&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)

<img src="assets/screenshots/lumen-touch-home.webp" width="230" alt="Home screen with unlock type and effect list" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/lumen-touch-colours.webp" width="230" alt="Effect settings with colour choices" />
<br/><sub>Screens from the app.</sub>

</div>

---

## Links

- Google Play: [play.google.com/store/apps/details?id=com.lumentouch.app](https://play.google.com/store/apps/details?id=com.lumentouch.app)

## Project at a Glance

| | |
|---|---|
| **What it is** | Animated unlock effects for Android, created by us |
| **Platform** | Android |
| **Interface** | 19 languages in the project |
| **Build** | React UI in a Capacitor shell with a Java overlay layer |

## Project Showcase

The images are screens of the app with its effect preview.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/lumen-touch-home.webp" width="200" alt="Home screen with unlock type and effect list"/><br/><sub><b>Home</b><br/>Fingerprint, face or both</sub></td>
    <td align="center"><img src="assets/screenshots/lumen-touch-colours.webp" width="200" alt="Effect settings with colour choices"/><br/><sub><b>Colours</b><br/>Per-effect tuning</sub></td>
    <td align="center"><img src="assets/screenshots/lumen-touch-emoji.webp" width="200" alt="Phone preview of an emoji burst effect"/><br/><sub><b>Emoji effect</b><br/>Preview</sub></td>
    <td align="center"><img src="assets/screenshots/lumen-touch-laser.webp" width="200" alt="Phone preview of the laser bolt effect"/><br/><sub><b>Laser bolt</b><br/>Preview</sub></td>
  </tr>
</table>

## Key Features

- **Effects.** Laser, bubble, aurora, comet, firework and more, with a free Laser Bolt.
- **Customisation.** Colour, position and tuning controls.
- **Guided setup.** Permission steps with an unlock test.
- **Effects shop.** Subscriptions and individual effects through Google Play.
- **Support.** In-app contact and bug reporting.

## Engineering Highlights

### Drawing on screen at unlock
- **Problem:** a web view cannot react to an unlock or draw over other screens by itself.
- **Approach:** a Java layer listens for the unlock and draws the overlay, while settings and previews are React inside Capacitor.
- **Outcome:** native behaviour with a single UI code base.

### Permissions without losing the user
- **Problem:** overlay apps need permissions that are easy to get wrong.
- **Approach:** a guided setup explains each step and ends with an unlock test.
- **Outcome:** users can confirm it works before leaving setup.

### Consent before ads and analytics
- **Problem:** tracking must not start before the user has a choice.
- **Approach:** ads and analytics are gated on consent.
- **Outcome:** predictable privacy behaviour.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Lumen Touch: Unlock Effects system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["UI"]
        N0_0["React screens"]
        N0_1["Effect preview"]
    end
    subgraph L1["Shell"]
        N1_0["Capacitor"]
    end
    subgraph L2["Android"]
        N2_0["Unlock listener"]
        N2_1["Overlay renderer"]
    end
    subgraph L3["Services"]
        N3_0["Play Billing"]
        N3_1["Firebase"]
        N3_2["Supabase"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| UI | React 19, TypeScript, TanStack Router, Vite, Tailwind CSS |
| Native | Capacitor, Java |
| Services | Google Play Billing, AdMob, Firebase, Supabase |
| Tests | Vitest, Playwright |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio case study. No source code is included. See [RIGHTS.md](RIGHTS.md) for usage terms.
