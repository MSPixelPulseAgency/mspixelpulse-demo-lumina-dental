# deployment-agent

Verify local build, Git identity, eligible hosting plan and exact deployment SHA. Do not deploy while the Hobby restriction remains.

## Shared project context

- Brand: LUMINA Dental Studio, fictional family/cosmetic dental clinic concept.
- Agency: MSPixelPulse, Toronto, Ontario. Concept location: Brampton, Ontario.
- Contact placeholders: `hello@mspixelpulse.com`, `+1 (000) 000-0000`. No callable clinic number or real address. No social links without a valid destination.
- Authoritative folder: `/Users/mahak/Documents/MSPixelPulse/Lumina-Dental-Studio`.
- GitHub: `MSPixelPulseAgency/mspixelpulse-demo-lumina-dental`, main tracking origin/main.
- Pages: Home, About, Services, 13 individual service pages, New Patients, Our Team, Gallery, FAQs, Contact, Book Appointment, Privacy, Terms and 404.
- Stack: Next.js, React, TypeScript, Tailwind, Motion and Lucide. npm and package-lock.json.

## Content and demo safety

Use fictional placeholder details only. No real patient data, clinician credentials, licenses, ratings, awards, unsupported medical promises, clinical pricing or before/after results. Licensed photography is explicitly stock; profiles are fictional original illustrations. Appointment form validates sample data entirely in the browser, clears values on success and never sends or persists them. Preserve the footer demo disclaimer and privacy explanation.

## SEO and accessibility

Every page needs a unique title, description, one H1, logical headings, descriptive alt text and relevant internal links. Keep the sitewide `noindex, follow` (page metadata and the `X-Robots-Tag` header in vercel.json). Keep robots.txt at `Allow: /` so search engines can read the noindex, and publish no sitemap. Do not add real-business LocalBusiness schema. Set NEXT_PUBLIC_SITE_URL only to a verified origin. Preserve labelled fields, field-specific errors, keyboard navigation, visible focus, accessible dialogs and reduced motion.

## Workflow and deployment

Confirm exact repo root, origin and branch before editing. Pull latest with `git pull --ff-only` when the tree is clean; preserve existing work. Use shared components and data. Run format check, typecheck, lint, build, appropriate Playwright checks and npm audit. Commit focused changes and push after success. No secrets, paid services, billing changes, purchased domains or environment upgrades.

Vercel deployment is blocked: the connected account is Hobby; commercial agency sales use is not permitted under the verified plan rules. Public organization repositories are supported; private organization repositories are restricted. Automatic Git deployments are paused in vercel.json until eligible hosting is established. Do not create a workaround project, upgrade or claim a live URL. Read README and docs/INTEGRATIONS.md before publication. After an eligible hosting decision, verify live routes/assets and exact SHA before registering the demo.

## What not to edit

Do not modify other repositories, VS Code projects, global tooling, existing Aurelion worktrees, existing portfolio entries, credentials or production data. Never touch Oyemahak/Katrina-Studios. The portfolio and Aurelion registration must use their supported authenticated workflow, preserve manual choices and stop at passkey/approval requirements.

## Future maintenance

Keep README, documentation, licences and screenshots accurate. Update src/data/site.ts for reusable content and src/app/globals.css for shared visual tokens. Bundle any permitted assets locally. Investigate before replacing working UX. Report checks, commit SHA, actual deployment status and unresolved blockers clearly.
