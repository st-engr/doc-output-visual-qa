# Visual QA Pipeline: Deterministic PDF Validation

A robust, containerized testing architecture for performing zero-tolerance visual regression checks on dynamically generated PDF documents. 

This repository serves as a proof-of-concept for solving inherent flakiness in document validation pipelines by utilizing **in-memory stream processing**, **network interception**, and **strictly deterministic runtime environments**.

---

## ⚙️ Architecture & Technical Implementation

Testing dynamically generated files (like financial invoices) via headless browsers introduces a specific set of challenges: Shadow DOM encapsulation, sub-pixel rendering discrepancies across operating systems, and heavy disk I/O bottlenecks. 

This framework bypasses standard DOM-based visual masking and traditional file-system downloads in favor of a decoupled, high-performance approach.

### 1. In-Memory Rasterization (Zero Disk I/O)
Traditionally, validating a generated PDF requires downloading the file to the runner's disk and utilizing external OS-level CLI tools for conversion, causing severe Disk I/O throttling in large test matrices.
*   **Implementation:** The framework intercepts the application's download stream directly via `tests/support/helpers/pdf-handler.ts`. The raw Node.js buffer is piped immediately into `pdf-img-convert`, rasterizing the vector data into a flat pixel map strictly within RAM. This completely eliminates disk write latency and allows for aggressive parallelization.

### 2. Upstream Data Determinism
Chrome encapsulates native PDF viewers within a closed shadow extension, rendering standard Playwright locators useless for visual masking of dynamic fields (e.g., auto-generated dates).
*   **Implementation:** Instead of attempting to mask the final output, the `InvoicePage` Page Object Model (`tests/support/page-object-models/invoice-page.ts`) enforces strict deterministic state *upstream*. By controlling the native UI widgets prior to generation, we guarantee identical pixel output without relying on fragile coordinate-based masking.

### 3. Containerized Runtime Determinism
Visual regression tests are highly susceptible to "flakiness" caused by OS-level font anti-aliasing engines (macOS Quartz vs. Windows ClearType vs. Linux FreeType). A snapshot taken on a local Mac will inherently fail on a Linux CI runner.
*   **Implementation:** The entire execution layer is encapsulated within a multi-stage Docker environment (`Dockerfile` and `docker-compose.yml`). This ensures that both local debugging and the GitHub Actions CI pipeline (`.github/workflows/playwright.yml`) execute against the exact same Linux kernel and graphical stack, yielding 100% deterministic visual matching.

### 4. Network Egress Optimization
*   **Implementation:** The `network-helper.ts` utility intercepts Playwright's network layer to aggressively block non-essential third-party trackers, external fonts, and unneeded assets. This reduces data egress, speeds up test execution, and eliminates timeout-related flakiness caused by external server latency.

---

## 📂 Project Structure

```text
├── .github/workflows/playwright.yml   # CI/CD orchestration and artifact triage
├── tests/
│   ├── __snapshots__/                 # Version-controlled baseline layout matrices
│   ├── document-datasets.ts           # Static test data structures
│   ├── pdf-output-validation.spec.ts  # Test orchestrator
│   └── support/
│       ├── helpers/
│       │   ├── network-helper.ts      # Network interception
│       │   └── pdf-handler.ts         # In-memory buffer conversion
│       └── page-object-models/
│           └── invoice-page.ts        # Encapsulated UI logic
├── Dockerfile                         # Multi-stage C++ dependency isolation
└── docker-compose.yml                 # Local execution manifest
```

---

## 🚀 Quick Start

### Prerequisites

* Docker Desktop
* Node.js (purely for local IDE IntelliSense autocomplete and typing definitions)

### Local IDE Workspace Prep
To clear missing package warnings out of your local IDE (like VS Code) without installing heavy graphic build tools onto your host system, fetch the typing libraries locally.

**Windows (PowerShell):**
```powershell
npm install pdf-img-convert --ignore-scripts
```

**macOS / Linux (Bash):**
```bash
npm install pdf-img-convert --ignore-scripts
```

### Initialization & Execution

The environment relies on native C++ binaries (`node-canvas`), which are isolated within the Docker build to prevent local dependency conflicts. All container orchestration runs natively across platforms via Docker Compose.

```bash
# Build the multi-stage environment cleanly inside Docker
docker-compose build --no-cache document-tests

# Execute the validation suite directly via compose
docker-compose run document-tests npx playwright test
```

### Updating Baselines

When intentional layout updates occur, overwrite and re-anchor the version-controlled snapshots:

```bash
docker-compose run --entrypoint "npx playwright test --update-snapshots" document-tests
```

### Interactive Debugging (Containerized UI Mode)

To visually debug execution traces or layout diffs without leaving the containerized context, expose the Playwright UI over your local network:

```bash
docker-compose run --service-ports -e CI=false document-tests npm run test:ui
```

Navigate to `http://localhost:8080` on your host machine to access the interactive dashboard.

---

## 🔄 CI/CD & Artifact Triage

The framework is deeply integrated with GitHub Actions. On failure, the runner automatically archives the `playwright-report/` directory. Developers can download the artifact zip to utilize Playwright's interactive slider tool for granular pixel mismatch inspection.

*Note: The tolerance parameters in `pdf-output-validation.spec.ts` are currently set to `maxDiffPixels: 0` to demonstrate strict matching constraints. In a production deployment across variable runner architectures, a minimal threshold (e.g., `maxDiffPixelRatio: 0.005`) is recommended to absorb sub-pixel rendering variations.*

---

## 🧹 Housekeeping

To wipe out stale background network structures, containers, and isolated volumes between testing cycles, execute:

```bash
docker-compose down --remove-orphans
```
