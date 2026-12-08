# Ashfeer Prayer Presenter (`ashfeer-presenter`)

Standalone web presenter (`ϣ̀ⲫⲏⲣ`) combining a *Monastic Vellum & Vigil* liturgical stage with bundled Coptic Orthodox datasets (`liturgy`, `psalmody`, `agpeya`, `katameros`, `synaxarium`).

## Quick Start

```bash
npm start
# or:
node server.js
```

Open `http://127.0.0.1:3000/` in your browser. On first load, `index.html` automatically fetches `data/manifest.json` and loads all 61 JSON datasets.

## Features

- **One-Click Event Selection**: Switch directly between **القداس الباسيلي**, **القداس الغريغوري**, **القداس الكيرلسي**, **رفع بخور عشية / باكر**, **تسبحة نصف الليل / عشية / باكر**, **الأجبية المقدسة**, **السنكسار اليومي**, and **القطمارس اليومي**.
- **Automated Liturgical Filters**: Automatically resolves the Coptic date (with 18:00 sunset rollover), liturgical season/feast, weekday, Adam/Watos tune, Agpeya hour, and conditional rows, with manual overrides for Season, Day, Tune, Bishop, Pope, and Rubrics.
- **Custom Coptic SVG Icons & Monastic Vellum Theme**: Light parchment (`#FBF8F2` / `#7A0009`) and Vigil dark (`#131314` / `#FFE088`) themes with inline Coptic SVG iconography.
