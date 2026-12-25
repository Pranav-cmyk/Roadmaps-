# SCARF Codebase Walkthrough & Polish

Your trainer-to-client app [scarf-platform](https://github.com/Pranav-cmyk/scarf-platform) already has strong bones: Obsidian-style `@xyflow/react` program canvas, sequential **Today** view for clients, `snapshot_json` frozen history, optimistic concurrency (`409`), and Argon2 + rotated cookie auth. Polish the real daily UX for **Archana & Harshita** before chasing flashy extras!

Focus on the friction points actual clients hit on a phone in the gym:
- Fast numeric entry for sets/reps/load/RPE without keyboard fighting
- Clear visual separation between **trainer-private notes** and **client-visible cues**
- Graceful empty/loading/offline-retry states inside `ClientToday.tsx`

**Read / clone:** [SCARF Platform Repo](https://github.com/Pranav-cmyk/scarf-platform) · [Your Client Routines (`Routine/`)](../../Routine/)

### Watch & learn

1. **Refresh the Exact SCARF Stack:** Skim [FastAPI + Postgres + SQLAlchemy + Alembic + Docker Compose](https://www.youtube.com/watch?v=JWQEostzy60) and [Setting Up Alembic with SQLAlchemy](https://www.youtube.com/watch?v=nt5sSr1A_qw) while tracing your backend routes.
2. **Safety Net Before Refactoring:** Watch [Pytest in 90 Minutes](https://www.youtube.com/watch?v=hoWPZMJ03UA) and add smoke tests before polishing.

### Try it

- [ ] Seed one full 4-week block from Archana's or Harshita's actual markdown routine into SCARF and walk through an entire workout on your phone via local Wi-Fi.
- [ ] Write down the top 5 UX annoyances you hit while logging sets/reps one-handed and turn them into GitHub Issues on `scarf-platform`.
- [ ] Verify that deleting or editing a canvas workout card leaves past completed logs in `ProgramProgress.tsx` completely intact.

---

← [[Docker Compose, Nginx & Testing (Pytest)]]  |  **Next:** [[Trainer-Client Comms & Notifications]] — Close the communication loop between trainers and clients right inside the workout flow.
