# akwen-web-prod1

Public-only production snapshot (no B2B portal).

Created from akwen-web by removing:
- src/app/b2b, src/app/api
- src/auth.ts, src/middleware.ts
- src/components/b2b, src/contexts, src/hooks, src/lib/b2b
- B2B navigation CTAs (header/footer/hero/home/kontakt)
- next-auth, xlsx, @react-pdf/renderer, date-fns, react-day-picker deps

Kept public routes: / /o-nas /oferta /produkty /dotacje /kontakt
