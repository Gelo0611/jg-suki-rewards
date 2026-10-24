# J&G Suki Rewards

Standalone customer loyalty website for J&G Chicken Pastil.

Source: `Gelo0611/jg-chicken-pastil-website`, staging branch `p1g-loyalty-mobile-qa`, commit `7b2a922`, `loyalty/` subtree.

- The separate Supabase loyalty project is `ptolespxxjvbvtzvlapr`.
- The existing J&G Chicken Pastil website and Sales Tracker V2 remain in their separate production project.
- Branded authentication email templates and Supabase security policies are configured separately in Supabase.
- Before public launch, review Auth redirect URLs, SMTP sender limits, and existing staging QA records.

The root `index.html` and PWA assets are served as a static website; configure Vercel Framework Preset = Other, Root Directory = `./`.