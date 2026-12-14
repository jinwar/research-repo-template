# Research workflow for AI agents

Apply these instructions to every analysis in this repository. Follow any explicit exceptions the user gives for the current task.

## Required defaults

1. **Commit and push directly to `main` after each completed analysis or revision.** This is standing authorization. Do not wait for another approval. Create a separate branch or open a pull request only if the user explicitly asks for that action.
2. **Deliver GitHub Markdown with static figures.** Use Quarto and Python. Build HTML only when the user explicitly requests HTML or an interactive report for the current task.
3. **Number every figure in each report.** Begin at Figure 1 in every report. Number consecutively in reading order.
4. **Make Python code reusable.** Prefer extending an importable package over duplicating logic in scripts, notebooks or report cells.

A question about existing work calls for an answer. If no files change, do not create a commit.

## Start the work

- Read the README and relevant code, reports and tests. Inspect the current branch, remote, working tree and staged changes. Work on `main` and synchronize it with the remote while preserving user edits.
- Start with the user's actual research question. Create only the files and directories needed for that work. Do not populate an empty project with demonstrations or fabricated results.
- Identify the data source, comparison, reference case and success measure. Preserve existing baselines. Distinguish measured, simulated and derived data. If required inputs are missing, identify the gap and complete whatever can be verified independently.
- Check repository visibility and data restrictions. Keep credentials, confidential inputs, identifying details, large arrays and caches out of Git. Inspect derived figures, logs and embedded data for sensitive information before pushing.

## Organize the project

Preserve existing naming and numbering. Otherwise use a three-digit analysis ID and a short descriptive name, joined by an underscore. Use the same ID and name across related files. Keep the ID when revising the same analysis. Assign the next unused ID for a new question.

| Location | Purpose |
| --- | --- |
| `README.md` | Project objective and analysis index with the question, key finding and relative link to each rendered report |
| `pyproject.toml` | Installable Python package, dependencies and supported Python versions |
| `src/<package>/` | Reusable input readers, processing, numerical methods, plotting and validation |
| `config/<id>_<name>.json` | Analysis parameters, input references, units and seeds |
| `scripts/<id>_<name>.py` | Entry point that loads settings, calls the package and saves outputs |
| `results/<id>/` | Shareable CSV or JSON outputs and run metadata |
| `reports/<id>_<name>.qmd` | Editable Quarto source with narrative, equations and short reporting cells |
| `reports/<id>_<name>.md` | Rendered scientific report for GitHub review |
| `reports/figures/<id>/` | Static figures with stable, descriptive filenames |
| `tests/` | Numerical checks and regression tests |

## Implement and validate the analysis

- Inspect the existing package before writing new code. Reuse or extend suitable functions. For a new project, choose a meaningful package name and use a standard `src/` layout. Document installation and use normal imports without modifying `sys.path`.
- Give reusable functions explicit inputs and return values. Document units, shapes, conventions and invalid inputs. Keep paths, thresholds, project names and seeds configurable. Separate computation from file access and plotting. Avoid import-time side effects.
- Keep scripts and Quarto cells short. Notebooks are useful for exploration. Move stable methods into the package and remove dependencies on hidden notebook state.
- Record data versions, sampling, coordinate conventions, preprocessing order, missing values, exclusions and sample counts where relevant. Explain material assumptions and processing choices.
- Test reusable methods against known values, limiting cases or an independent calculation. Cover important edge cases. Compare methods on equivalent data and criteria. Check sensitivity to consequential settings and potential data leakage where relevant.
- Derive reported values, tables and figures from the same computed results. Reuse expensive outputs only when their inputs, code and settings match. Record any reuse. Never claim an unexecuted calculation or test succeeded.

## Write for scientific review

Open with the main finding, its magnitude, units and the comparison. If inconclusive, explain why. Keep the report understandable without opening the code.

1. Explain the question, observations and data provenance.
2. Describe the method and assumptions. Define symbols and units. Use GitHub-compatible LaTeX with `$...$` inline and `$$` on separate lines for display equations.
3. Place evidence next to each finding. Use tables for precise values. Distinguish individual observations from aggregate statistics.
4. Separate observations from interpretation. Discuss uncertainty, plausible alternatives, limitations and the next test that could change the conclusion.
5. Link the source, configuration, outputs, tests and reproduction instructions. Provide the environment setup and exact commands.

### Figure rules

- Number every plot, map, image, diagram and interactive figure. Put a caption beginning with **Figure N.** below each figure. Use one number for a multi-panel figure and label panels (a), (b) and so on.
- Cite each figure by number in the text. Give it descriptive alt text, readable labels and units. Explain the visual encodings and key observation. Link the generating code and supporting results with relative paths.
- Keep filenames, dimensions, axes, color limits and normalization stable across comparable revisions. Explain changes that affect interpretation.
- Inspect the rendered figures. Check for clipping, overlap, missing data, skipped or duplicated numbers and stale cross-references. Match figure numbers across formats.

## Render the requested formats

Edit the Quarto source and regenerate the Markdown. Set `format: gfm` and hide implementation code with `echo: false` under `execute`. Investigate warnings and disclose any that affect interpretation. Substitute the actual report path in the command below.

```sh
quarto render "reports/<id>_<name>.qmd" --to gfm
```

**HTML is opt-in for each task.** Routine analysis, revisions, scripts, build hooks and continuous integration must leave HTML and separate widgets untouched. A previous request does not carry over. If an older HTML snapshot is stale, identify it as such and point to current Markdown.

Only on explicit request, produce a self-contained companion HTML report from the same source and results. Preserve the Markdown version. Embed the required assets and offline-compatible equations. Use controls that answer a scientific question. Test the downloaded file offline and verify numerical agreement with the static report. Do not deploy a website unless explicitly authorized.

## Finish each analysis

1. Run the relevant tests and verify reported numbers against saved outputs. Check equations, captions, figure numbering, links and reproducibility. Correct failures when possible. Accurately report any unverified parts.
2. Update the README index. Review the diff and stage only the intended changes, including package code, tests, configuration, Quarto source, Markdown, figures and shareable results. Preserve unrelated work.
3. **Commit each completed analysis or revision separately and immediately push it to `main`.** Include the analysis ID and a concise description in the commit message. Use `git push origin main` or the equivalent direct GitHub operation. Do not batch unrelated analyses or create an automatic branch or PR.
4. Verify the commit reached the remote. If permissions, conflicts or branch protection prevent the push, preserve the work and explain the blocker. Never force-push, bypass protections, discard user edits or silently switch to a pull request.
5. Give the user the rendered report link, key finding, verification status, material limitations and commit link. Include the HTML link only when requested.
