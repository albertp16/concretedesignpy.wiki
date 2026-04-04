# API Reference

All endpoints accept `POST` requests with JSON body and return JSON responses.

Base URL: `http://localhost:5000`

## Beam Endpoints

| Endpoint | Description |
|---|---|
| `POST /api/beam/moment` | Beam moment capacity — strain compatibility with iterative neutral axis solver |
| `POST /api/beam/shear` | Shear strength or spacing calculation |
| `POST /api/beam/shear-design` | Beam shear design per ACI 318M-14 |
| `POST /api/beam/shear-design/export` | Export shear design results to Excel (.xlsx) |
| `POST /api/beam/shear-torsion` | Combined shear and torsion design |
| `POST /api/beam/torsion` | Torsion design checks |
| `POST /api/beam/deflection` | Immediate and long-term deflection check |

## Column Endpoints

| Endpoint | Description |
|---|---|
| `POST /api/column/interaction` | P-M interaction diagram with Plotly visualization |
| `POST /api/column/flexural` | Minimum flexural strength ratio (column-to-beam) |

## Joint Endpoints

| Endpoint | Description |
|---|---|
| `POST /api/joint/shear` | Joint shear verification for special moment frames (Section 422.7) |

## Section Endpoints

| Endpoint | Description |
|---|---|
| `POST /api/section/development-length` | Hook geometry for deformed bars and stirrups (Section 425) |
| `POST /api/section/moment-curvature` | M-phi analysis — 6-point quick method (ACI 318-19) |
| `POST /api/section/moment-curvature-advanced` | M-phi analysis — Hognestad incremental, fiber approach, axial load |
| `POST /api/section/rebar-layout` | Generate rebar layout coordinates for section visualization |
| `POST /api/section/alternative-inertia` | Alternative effective moment of inertia (Section 424.2.3.5) |

## Mander Endpoints

| Endpoint | Description |
|---|---|
| `POST /api/mander/confined` | Full Mander confined concrete model — stress-strain curve, 13-step report |
| `POST /api/mander/ratio` | Confined strength ratio calculation only |

---

**Total: 17 endpoints**
