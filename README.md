Sentient Epoch
Sentient Epoch is a production-shaped MVP for a living AI civilization simulator. It combines a reusable server-side TypeScript simulation engine with a realtime Next.js 15 dashboard.

What exists in this MVP
Procedural tile world with climate, terrain, biomes, danger, fertility, rivers, oceans, and resources.
Three autonomous civilizations with ideology, religion, politics, agents, territory, technology, economy, military, and memory.
Modular systems for economy, diplomacy, war, technology, religion, history, memory, agents, and world expansion.
Emergent historical timeline, news, archive, diplomatic relationships, wars, betrayals, crises, discoveries, and cultural drift.
Next.js dark sci-fi dashboard with world map, civilization panels, timeline, diplomacy, archive, resources, event feed, and god mode controls.
Optional Socket.io realtime server plus a browser-local simulation fallback for Vercel previews.
Supabase save/load adapter with graceful no-env fallback.
Local development
npm install
npm run dev
For a Node-hosted realtime simulation process:

npm run dev:realtime
Then set NEXT_PUBLIC_SOCKET_URL=http://localhost:3031 and run the Next app.

Architecture
The simulation is deliberately separated from rendering:

engine/ owns the simulation lifecycle.
world/, civilizations/, economy/, diplomacy/, war/, technology/, religion/, history/, memory/, and ai/ contain domain systems.
components/ renders the control dashboard.
server/ contains the Socket.io realtime host.
app/api/ exposes Vercel-compatible HTTP endpoints.
Supabase
Create a simulation_saves table with:

create table simulation_saves (
  id text primary key,
  payload jsonb not null,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
Set the variables in .env.local from .env.example.

Official deployment
The project is ready for Vercel deployment.

npx vercel login
npx vercel --prod
If you prefer token-based deployment:

set VERCEL_TOKEN=your_token_here
npx vercel --prod --token %VERCEL_TOKEN%
The included .vercelignore keeps local caches, logs, build output, and environment files out of the deployment bundle.

On Windows, you can also run:

deploy-public.bat
or:

.\deploy-public.ps1
