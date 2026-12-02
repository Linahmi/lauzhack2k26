# <img width="442" height="182" alt="routes" src="https://github.com/user-attachments/assets/d8411f0d-a640-4fe3-ac5c-e3be095fb74e" />

**Don't predict the future. Make it explorable.**

What if I move out, work fewer hours, or study abroad?

**routes** is a cross-platform financial decision explorer that helps people understand the financial impact of life decisions, compare alternatives and navigate uncertainty — without deciding for them.

Built at **LauzHack 2026** for the UBS AI Financial Twin, IMC Tech for Good and JetBrains Kotlin Multiplatform challenges.

## Three perspectives, one decision

- **Guardian — What could go wrong?** Stress-test decisions and identify financial risks.
- **Skeptic — What are we assuming?** Uncover uncertainties and challenge assumptions.
- **Explorer — What else is possible?** Explore alternative scenarios while respecting personal commitments.

## Architecture

Built with **Kotlin Multiplatform and Compose Multiplatform**, routes combines:

- **Shared financial engine:** deterministic simulations, scenario comparisons and stress tests.
- **Android:** mobile exploration with touch and optional Gemini Live voice interaction.
- **Desktop:** interactive visualization and scenario comparison.
- **Research services:** external information and contextual insights.

AI helps interpret questions. The Kotlin engine calculates the results, using integer-based CHF arithmetic for financial precision.

## Getting started

Requirements: JDK 17+, Android SDK 36 for mobile builds.

```bash
# Run tests
./gradlew :core:allTests

# Launch Desktop
./gradlew :composeApp:run

# Build Android APK
./gradlew :androidApp:assembleDebug

# Install Android app
./gradlew :androidApp:installDebug
```

## Repository structure

| Module | Purpose |
|---|---|
| `core/` | Shared financial engine and tests |
| `composeApp/` | Compose UI and Desktop application |
| `androidApp/` | Android application |
| `research-server/` | Research services |
| `speech-token-service/` | Gemini voice authentication |

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Engineering decisions](docs/DECISIONS.md)
- [Research agent](docs/RESEARCH_AGENT.md)
- [Financial validation](docs/UBS_REFERENCE_NOTES.md)
- [Market data and provenance](docs/MARKET_DATA.md)
- [Voice setup](speech-token-service/README.md)

## Responsible by design

routes explores conditional scenarios, not predictions or financial advice. Assumptions remain transparent, personal constraints are respected, and the final decision stays with the user.

---

**Explore the possibilities. Understand the trade-offs. Make your own decision.**
