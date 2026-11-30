# Portfolio — CampusLoop update

Existing React/Vite portfolio with CampusLoop case study at `/projects/campusloop` and static demo at `/campusloop-demo.html`.

## Update existing GitHub repository (Windows)
1. Open your existing GitHub repository, choose Code > Download ZIP or clone it using GitHub Desktop.
2. Prefer GitHub Desktop: File > Clone repository, select your existing repository. Open its local folder.
3. Extract this update ZIP separately. Copy its contents (client, server, root files) into the cloned repository folder, replacing matching files. Do not replace or delete `.git`. Do not upload the outer folder as a nested directory.
4. In GitHub Desktop review changes, commit to main (or your production branch), then Push origin. Vercel should redeploy automatically if connected to that branch.

## Vercel settings
Keep the existing project and domain. Root Directory: `client`; Framework: Vite; Install: `npm ci`; Build: `npm run build`; Output: `dist`. The existing client/vercel.json handles direct route navigation. No environment variables needed for CampusLoop. Existing contact form requires its existing backend configuration.

## Local check
Node 22 recommended. From repository root run `cd client`, `npm ci`, `npm run build`, `npm run dev`. Open the URL Vite prints. Verify home, projects, CampusLoop, screen gallery, PDF, tokens and demo. Build was not executable in the authoring environment because npm dependencies could not be downloaded.

## Assignment notes
Original research, validated personas, native Figma variable exports, and original group prototype/product URL were not supplied. The case study explicitly labels inferred journeys and approximate tokens. Replace these with actual group artifacts when available. The frontend demo is illustrative, not the original prototype. The supplied 192 MB PDF was converted into individual screen images and a smaller PDF to avoid GitHub file limits.
