# Engineering Challenges

## 1. Drawing on screen at unlock

**Problem:** a web view cannot react to an unlock or draw over other screens by itself.

**Approach:** a Java layer listens for the unlock and draws the overlay, while settings and previews are React inside Capacitor.

**Trade-off:** effects have to be kept consistent between the preview and the native overlay.

**Outcome:** native behaviour with a single UI code base.

## 2. Permissions without losing the user

**Problem:** overlay apps need permissions that are easy to get wrong.

**Approach:** a guided setup explains each step and ends with an unlock test.

**Trade-off:** more onboarding screens.

**Outcome:** users can confirm it works before leaving setup.

## 3. Consent before ads and analytics

**Problem:** tracking must not start before the user has a choice.

**Approach:** ads and analytics are gated on consent.

**Trade-off:** less data until consent is given.

**Outcome:** predictable privacy behaviour.
