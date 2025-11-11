# Success Tutoring — Unified Portal (Feedback + Print)

A single Next.js app for tutors:
- **Feedback** (email parents with templates & CSV curriculum)
- **Print** (browse catalog via proxy, print single or topic)
- Password login, dark/light mode, mobile-first UI
- Contacts are admin-only via Google Sheets (no Contacts page)
- Logging to Apps Script

## Local
```bash
cp .env.local.example .env.local
# fill env vars
npm install
PORT=3000 npm run dev
# open http://localhost:3000
```

## Vercel
```bash
npx vercel link
# add env vars for production (+ preview if desired)
npx vercel --prod
```

## Env Vars
See `.env.local.example` for the full list.
This build includes `@types/papaparse` to satisfy TypeScript on Vercel.
