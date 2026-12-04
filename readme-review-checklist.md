# Artifact checklist (SEAMS 2027 artifact track)

Tick (`[x]`) what you want Claude to fix, or tick it yourself when done.
This file is a scratch note: don't commit it, and delete it before submitting.

Target badges: **Functional** or **Reusable**, plus **Available**.

## 1. Verify that everything runs (Functional: "Exercisable") — you, on your machine

Nothing below has been run since today's changes (the build could not run in Claude's environment).
Best done on a fresh clone / extracted copy, as a reviewer would.

- [ ] 1.1 `./gradlew compileKotlin` builds (covers the `Star` default change).
- [ ] 1.2 One graphic run per kind opens and looks right: `./gradlew runDynamicPopulationPositionBasedGraphic`, `./gradlew runPositionBasedGraphic` (communication range now 30, [1, 100]), `./gradlew runRuntimePositioningGraphic`.
- [ ] 1.3 Batches now use the YAML `terminate`: `MAX_SEED=0 ./gradlew runRuntimePositioningBatch` stops at 1800 s; a fixed-population batch stops at 1000 s; a dynamic one at 3000 s.
- [ ] 1.4 `./run-batches.sh 0` runs the three dynamic-population batches.
- [ ] 1.5 `docker compose build` works (charts image now `python:3.15.0`, images named `local/...`).
- [ ] 1.6 `MAX_SEED=0 docker compose up` runs end to end and fills `data/` and `charts/`.
- [ ] 1.7 Native Python 3.15: `pip install -r requirements.txt` (pyyaml 6.0.4, no xarray), then `python process.py` and `python python/plot_paper_voronoi.py` produce the files of the "Paper figures" table.
- [ ] 1.8 The quick-start scripts work from the anonymized link (`curl … position-based.sh | sh`).
- [ ] 1.9 The charts from the final data match the paper (Figures 6–12) and the numbers in "Check the results".

## 2. Completeness and availability (Functional: "Complete"; Available)

- [ ] 2.1 Archive a tagged release on Zenodo (not GitHub / anonymous.4open.science), and put the DOI and link in the README (now `TBD`) and in the paper.
- [ ] 2.2 Include the final data (`data/`, ~8 GB, less compressed) in the Zenodo record, so reviewers can regenerate the figures without re-running the 672 simulations.
- [ ] 2.3 Then add a README route "generate the charts from the provided data" (where to download, where to extract).
- [ ] 2.4 Give real runtimes in the README (one run, one full batch, charts) on your workstation, instead of "up to several hours".

## 3. Documentation (Reusable)

- [ ] 3.1 Add a README section "Add a new experiment or figure": copy the closest YAML, rename `filename`, keep the exporters (`FormationMetrics`, `CoverageMetrics`, `DevicePositionsExporter` with the right `placement`), add the scenario to `SCENARIOS` in `python/config.py`, run the plotters.
- [ ] 3.2 Document that batches sweep only `seed`, `shape`, and `start` (hard-coded in `build.gradle.kts`): a new variable needs to be added there.
- [ ] 3.3 Document that `python/plot_runtime.py` hard-codes the switch times (600, 1200) and the 300 s shape period of `runtimePositioningEntrypoint`.
- [ ] 3.4 Mention the duration of the fixed-population scenarios (1000 s) in the README.
- [ ] 3.5 (optional) A few Kotlin tests for the SDF package (e.g., sign and distance of the primitives); only `python/test_fairness.py` exists now.
- [ ] 3.6 (optional) A short video (max 5 minutes) demonstrating the artifact.

### `python/README.md` (old C items)

- [ ] C1. Remove (or ship the script for) the "Final run" section: `scripts/regenerate-final-visuals.py` does not exist; `logs/final-visuals/` and `data-before-final-run-*` are local notes. **Most visible problem left.**
- [ ] C2. Document `plot_paper_voronoi.py` (it is now in the root README table, but not in `python/README.md`).
- [ ] C3. Add `plot_runtime.py` and `plot_paper_voronoi.py` to the Files table.
- [ ] C4. YAML example shows `interval: 5.0`; all YAMLs use `2.0`.
- [ ] C5. `placement` values: add `runtime`.
- [ ] C6. Quick start comment "(or M, S, G)" → "(or M, S, G, F, R)".
- [ ] C7. Explain the legend label "outside start" for `start=left` (or rename one of them).

### Root README (left open)

- [ ] A8. The About text says formations are composed through "blending operators", but `SDF.kt` has none (only min/max, offsets, transforms): reword, or add a smooth union.
- [ ] B10. SEAMS 2027 in the text vs `2026` in the repository name: clarify or leave as is.

## 4. Anonymity (double-blind review)

- [ ] 4.1 Check that anonymous.4open.science hides `angelacortecchia` and `angelacorte` (still in `.github/workflows/build-and-deploy.yml` and `CHANGELOG.md`), or remove/blank them in the review copy.
- [ ] 4.2 Check that nothing else identifies you in the anonymized copy (e.g., `.idea/`, `package.json`, git history if exposed).

## 5. Release pipeline (not part of the artifact, but currently broken)

- [ ] 5.1 `release.config.js` runs `git add .env`, but `.env` is in `.gitignore`: the publish step fails. Use `git add -f .env`, or stop committing `.env`.

## 6. Before submitting

- [ ] 6.1 Delete this file (`readme-review-checklist.md`).
- [ ] 6.2 Commit the pending changes (README files, YAMLs, `build.gradle.kts`, `Star.kt`, `shapes.yml`, `requirements.txt`, Dockerfile, `docker-compose.yml`, workflow).

---

## Done today

- A1–A3, A5–A7, A9–A11: factual fixes (Java 21, Python 3.15, data folders, Docker seeds and volumes, hexagon, deployment, run counts); A5 `terminate` added to `displacementBased.yml` and `distanceBased.yml`.
- A4: communication range of every scenario aligned to the dynamic-population one (`[30, 1, 100, 12, 6]`).
- B1–B9: README restructured (no repetitions, graphical-mode section, Implementation section, goals G1–G4, default shape, typos, `docker compose`); B7: cluster compose and `autogit.sh` removed, `entrypoint/` comment fixed.
- D1–D5: SDF README fixed (`LocalBorder`, `Ring`, `area`/`deepestPointFrom`, naming notes); `Star` default spikiness fixed in code.
- Batches no longer override `terminate`; `shapes.yml` comments use the current scenario names.
- README: "Paper figures" table, "Check the results" (from Section V-C), License section, 20 GB of disk.
- `xarray` dropped, `pyyaml` 6.0.4, charts image on Python 3.15; Docker image names without your name.
