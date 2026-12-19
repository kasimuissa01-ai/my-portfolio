# kaThim Portfolio

Static portfolio landing page for **kaThim** — cinematic Swahili before-and-after sales videos for skincare, cosmetics and hair brands.

## Before you deploy (important)
Open `index.html`, search for `WHATSAPP_NUMBER`, and replace the placeholder with the real WhatsApp number in international format without `+` or spaces (example: `2557XXXXXXXX`). Every WhatsApp button on the page uses that one value.

## Deploy on Vercel via GitHub
1. Create a new GitHub repository, e.g. `kathim-portfolio`.
2. Upload `index.html` (and this README) to the repository root.
3. Go to vercel.com → **Add New → Project** → import the GitHub repository.
4. Framework preset: **Other**. No build command. Output directory: leave empty / root.
5. Click **Deploy**. Vercel gives you a live URL like `kathim-portfolio.vercel.app`.
6. Optional: add a custom domain in Vercel → Project → Settings → Domains.

Every future push to the GitHub repo redeploys automatically.

## Notes
- The page is one self-contained `index.html` (images and videos are embedded), so there are no asset paths to break. It is about 11 MB because of the embedded videos.
- Client feedback is shown anonymously until brand names and permission are confirmed.
- The Dove video is labelled as a concept sample / style proof only.
- Pricing shown: TSh 25,000 one video, TSh 75,000 three-video Test Pack, half to start and half on delivery.

## Update 2026-12-19
- WhatsApp CTA is set to +255 619 738 712.
- Client feedback is shown as real screenshot images.
- Supabase-ready work videos: fill `SUPABASE_URL` and `SUPABASE_ANON_KEY` at the top of the script in `index.html`. Create table `portfolio_videos` with columns `title`, `category`, `video_url`, `poster_url`, `description`, `sort_order`, `is_published`. Enable Row Level Security with a public SELECT policy for published rows. `video_url` can be a Supabase Storage public URL. Use the anon/public key only — never the service_role key. Until configured, the embedded videos show as fallback.
