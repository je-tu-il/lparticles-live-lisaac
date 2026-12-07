# lparticles_live — Real-Time 100,000-Particle Interactive Window in LisaacΩ

**lparticles_live** opens a native **1280×720** Windows window and renders **100,000 interactive particles** in real time (zero external dependencies, **105 KB** native binary).

- **Move mouse**: gentle gravity well
- **Hold Left Click**: strong particle attractor
- **ESC**: quit

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lparticles_live\lparticles_live.li -hyper_boost -cc_option "-march=native -ffast-math -lgdi32 -luser32" -q
.\projects\lparticles_live\lparticles_live.exe
```
