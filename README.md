# Akwen Web — prod1 (strona publiczna)

Wersja produkcyjna **tylko ze stroną publiczną** (bez portalu B2B).

## Trasy

- `/` — strona główna  
- `/o-nas`  
- `/oferta`  
- `/produkty`  
- `/dotacje`  
- `/kontakt`  

Portal B2B (`/b2b/*`), auth, API mock i komponenty B2B zostały usunięte z tej kopii.

Pełny monolit z B2B: repozytorium `akwen-web`.

## Uruchomienie

```bash
npm install
npm run dev
```

Build produkcyjny:

```bash
npm run build
npm start
```
