# akwen-web-prod1 — strona publiczna AKWEN

Produkcyjna kopia **bez portalu B2B**.

## Trasy (build OK)

| Route | Opis |
|-------|------|
| `/` | Strona główna |
| `/o-nas` | O nas, wyróżnienia |
| `/oferta` | Kategorie oferty |
| `/produkty` | Produkty litewskie |
| `/dotacje` | KPO / dotacje (HTML z .docx) |
| `/kontakt` | Kontakt handlowy |

## Usunięte względem monorepo `akwen-web`

- Cały `/b2b/*`, middleware, Auth.js
- API mock (`/api/*`)
- `components/b2b`, `contexts`, `hooks`, `lib/b2b`
- Linki „Portal B2B” w header/footer/hero/home/kontakt

## Stack (uproszczony)

Next.js 15 · React 19 · Tailwind 4 · framer-motion · mammoth (dotacje)

## Uruchomienie

```bash
cd ../akwen-web-prod1
npm install
npm run dev
```
