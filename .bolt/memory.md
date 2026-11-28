# Project memory

## Product intent & audience

- Web application involving products with images and custom prints functionality
- Two Supabase Storage buckets in use: `product-images` and `custom-prints`, suggesting product catalog + custom/personalized print offerings
- Audience likely end-users shopping for or viewing products with customization options

## Brand personality & voice

- Production-quality, polished presentation expected by default
- Direct, helpful tone in support/troubleshooting communication

## Visual design & UX direction

- Vite + React stack with JSX
- Tailwind CSS for styling; no additional UI theme packages unless explicitly requested
- Lucide React for icons and logos
- Design goal: beautiful, non-generic, production-worthy pages
- Responsive behavior and accessibility expected as part of production quality

## Decisions, constraints & rationale

- Supabase used for file storage backend
- Files organized into separate buckets by purpose (`product-images`, `custom-prints`) rather than a single bucket with folders
- Downloads handled via Supabase dashboard for manual retrieval; no client-side download flow implemented yet
- Storage architecture sourced from Bolt troubleshooting guidance on external storage services

## Open questions & assumptions

- Assumption: `product-images` and `custom-prints` are Supabase Storage buckets, not nested folders within one bucket
- Unknown: whether custom prints are user-uploaded content or system-generated assets
- Unknown: whether there is a frontend upload/management interface or only dashboard access
- Unknown: whether RLS (Row Level Security) policies are configured on storage buckets
- Unknown: full product domain (e-commerce, portfolio, print-on-demand service, etc.)
- No `.bolt/prompt` instructions restated here; authoritative guidance lives in that file