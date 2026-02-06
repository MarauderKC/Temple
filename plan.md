# Project Temple: Development Roadmap

## Phase 0: The "Handshake" (System Setup & Tooling)
**Goal:** Both laptops set up, GitHub repo connected, and "Hello World" running on both ends.
- [ ] **Task 0.1 (Pratyush):** Initialize GitHub Repo, `.gitignore`, and set Line Ending rules (`.gitattributes`).
- [ ] **Task 0.2 (Pranjal):** Install Android Studio on Mac, connect to GitHub, clone the repo.
- [ ] **Task 0.3 (Both):** Verify Tailscale/Network connection (Ping test).

## Phase 1: Foundation (Month 1)
**Goal:** Pratyush builds the Data Engine; Pranjal builds the Visual Shell.
- [ ] **Task 1.1 (Backend):** Build `ingest.py` to fetch YouTube data and generate embeddings (Gemini Flash).
- [ ] **Task 1.2 (Backend):** Set up DuckDB for vector storage.
- [ ] **Task 1.3 (Frontend):** Create "Static" UI (Home Screen & Video Player) using Jetpack Compose (Mock data only).

## Phase 2: Integration (Month 2)
**Goal:** Connect the App to the Server.
- [ ] **Task 2.1 (Backend):** Build `server.py` (FastAPI) with a `/feed` endpoint.
- [ ] **Task 2.2 (Frontend):** Implement Retrofit to fetch JSON from the API.
- [ ] **Task 2.3 (System):** Implement "The Zipper" logic (80% Recent / 20% Hidden Gems) in the API.

## Phase 3: The "Brain" (Month 3)
**Goal:** Personalization.
- [ ] **Task 3.1 (Backend):** Implement User History Logging.
- [ ] **Task 3.2 (ML):** Train/Implement the PyTorch GRU for user vectors.

## Phase 4: Polish (Month 4)
- [ ] Cache feeds for offline viewing (Room DB).
- [ ] Final UI cleanup and Internship Portfolio prep.