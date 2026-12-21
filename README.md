Single-view depth/height estimation frontend, built for Smart India Hackathon problem statement 26175 (ISRO, Department of Space).

Everything backend-related is isolated in lib/api.ts. Three functions are stubbed there:
submitImageForProcessing(file, previewUrl)
getProcessingStatus(jobId)
requestDownload(resultId)
Until NEXT_PUBLIC_API_BASE_URL is set, the app runs entirely on local demo data from lib/mock-data.ts (with an artificial delay so the processing state is visible). That file is safe to delete once a real backend exists — no component imports it directly.
Shared data shapes (ProcessedResult, DepthData, Layer, ViewerState, etc.) live in types/index.ts. Update those once the real API contract is known; components only depend on the type names, not on how they're filled.

Structure:
app/                 routes (/ and /workspace)
components/          landing-page sections + shared UI primitives
components/workspace/ upload, processing, viewer, and viewer controls
data/                 static content (nav links, features, team)
lib/                  api.ts (backend abstraction) + mock-data.ts (demo only)
types/                 shared TypeScript types

Notes on the 3D viewer:
components/workspace/Viewer.tsx is a dependency-free CSS-3D flythrough (WASD move, Q/E vertical, Shift to speed up, mouse look via Pointer Lock, Esc to release). It renders the uploaded image as a small stack of parallax planes just to demonstrate the navigation model — it is not a real reconstruction. The camera state (x, y, z, yaw, pitch) is the contract a real renderer should consume: swapping in a react-three-fiber <Canvas> that reads the same camera state means the toolbar, layer panel, and elevation control keep working unmodified.
