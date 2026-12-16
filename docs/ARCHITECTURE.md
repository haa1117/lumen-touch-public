# Architecture

A React interface in Capacitor configures a native overlay.

![System overview](../assets/diagrams/system-overview.svg)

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

## Layers

| Layer | Parts |
|---|---|
| UI | React screens, Effect preview |
| Shell | Capacitor |
| Android | Unlock listener, Overlay renderer |
| Services | Play Billing, Firebase, Supabase |

## Main flow

1. The user grants permissions and picks an effect.
2. The native listener detects an unlock.
3. The overlay draws the chosen effect.
4. The app returns out of the way.

The labels here are conceptual. They do not reproduce production identifiers.
