---
inclusion: always
---

# Project Structure: Costume Lab

```text
kiroween/
├── .kiro/
│   ├── steering/          # product.md, tech.md, structure.md
│   ├── specs/costume-lab/ # requirements.md, design.md, tasks.md
│   └── hooks/             # run-tests.json
├── index.html             # whole app (markup, styles, logic)
├── README.md
└── LICENSE
```

## Conventions
- `index.html` keeps markup, CSS and JS together for a zero-install demo
- Costume data is a `COSTUMES` array; each entry has `id`, `name`, `occasions`, `scary`, `budget`, `group`, `materials`, `difficulty`, `time`, `steps`
- Favourites key: `costumeLabFavourites` in localStorage
- Do not add `/.kiro` or its subfolders to `.gitignore`
