# Research workflow for AI agents

Apply these instructions to every analysis in this repository. Follow any explicit exceptions the user gives for the current task.

## Required defaults

1. **Commit and push directly to `main` after each completed analysis or revision.** This is standing authorization. Do not wait for another approval. Create a separate branch or open a pull request only if the user explicitly asks for that action.
2. **Use Python and plain Markdown by default.** Run Python scripts to generate static figures and numerical outputs. Write the scientific report directly in the GitHub-readable `.md` file. Build HTML only when the user explicitly requests HTML or an interactive report for the current task.
3. **Number every figure in each report.** Begin at Figure 1 in every report. Number consecutively in reading order.
4. **Make Python code reusable.** Prefer extending an importable package over duplicating logic in scripts, notebooks or reports.
5. **Focus reports on how the data were processed and plotted.** Keep observations brief and quantitative. Offer scientific interpretation only when requested. Include the user’s own comments and interpretations in the notebook or report when they ask.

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
| `README.md` | Project objective and analysis index with the objective, main processing steps, plotted quantities and relative link to each Markdown report |
| `pyproject.toml` | Installable Python package, dependencies and supported Python versions |
| `src/<package>/` | Reusable input readers, processing, numerical methods, plotting and validation |
| `config/<id>_<name>.json` | Analysis parameters, input references, units and seeds |
| `scripts/<id>_<name>.py` | Entry point that loads settings, calls the package and saves outputs |
| `results/<id>/` | Shareable CSV or JSON outputs and run metadata |
| `reports/<id>_<name>.md` | Editable scientific report and primary GitHub review document |
| `reports/figures/<id>/` | Static figures with stable, descriptive filenames |
| `tests/` | Numerical checks and regression tests |

## Implement and validate the analysis

- Inspect the existing package before writing new code. Reuse or extend suitable functions. For a new project, choose a meaningful package name and use a standard `src/` layout. Document installation and use normal imports without modifying `sys.path`.
- Give reusable functions explicit inputs and return values. Document units, shapes, conventions and invalid inputs. Keep paths, thresholds, project names and seeds configurable. Separate computation from file access and plotting. Avoid import-time side effects.
- Keep analysis scripts short. Notebooks are useful for exploration. Move stable methods into the package and remove dependencies on hidden notebook state.
- Record data versions, sampling, coordinate conventions, preprocessing order, missing values, exclusions and sample counts where relevant. Explain material assumptions and processing choices.
- Test reusable methods against known values, limiting cases or an independent calculation. Cover important edge cases. Compare methods on equivalent data and criteria. Check sensitivity to consequential settings and potential data leakage where relevant.
- Derive reported values, tables and figures from the same computed results. Reuse expensive outputs only when their inputs, code and settings match. Record any reuse. Never claim an unexecuted calculation or test succeeded.

## Write a methods-focused report

Open with the objective, the input data and what the figures display. Give readers enough detail to trace a raw observation to a plotted value without opening the code. Document the settings actually used, including relevant defaults. If a setting cannot be verified, say so.

1. **Inputs and selection.** Identify the data source and version, variables, units, sampling intervals and coordinate conventions. Specify the time, depth, spatial or channel ranges used. Give counts before and after exclusions where relevant.
2. **Processing sequence.** List operations in execution order. For each substantive step, state what went in, what was done, the parameter values and units, and what came out. Include applicable details such as missing-value handling, detrending, filter type and order, cutoff frequencies, resampling, window length and overlap, stacking, interpolation and normalization. Identify the dimension each operation acts on.
3. **Computed quantities.** Define derived values, reference levels, sign conventions and aggregation statistics. Give equations where they clarify the computation. Use GitHub-compatible LaTeX with `$...$` inline and `$$` on separate lines for display equations.
4. **Figures.** Explain how the processed values map to each plot or panel. Describe common settings once, then document figure-specific differences next to the relevant figure. Distinguish transformations applied to saved data from display-only choices such as gain, clipping or color limits.
5. **Observations and quality checks.** Keep this brief. Report directly measured differences, counts, ranges and data-quality limitations relevant to reading the plots. Flag processing artifacts or uncertainty that could materially affect the comparison. Avoid speculation about causes, physical mechanisms or broader implications. When the user requests the agent’s interpretation, put it in a separate, concise section and distinguish inference from observation.
6. End every report with a **Reproduction** section. Include environment setup, dependencies, required inputs, configuration, tests and exact commands to run from the repository root.

### User comments and interpretations

When the user asks to include their comments or interpretation, add them beside the relevant figure or result in the requested document. In a notebook, use a Markdown cell. In a report, use a short paragraph. Identify the contribution as the user’s comment or interpretation and keep it distinct from computed observations. Preserve their meaning, qualifications and level of certainty. Quote verbatim when requested. Do not add new interpretations, present a hypothesis as a verified result or treat discussion alone as a request to include it.

### Reproduction section

- For each figure, list every project Python file required to reproduce it. Include the entry-point script and any local modules it depends on for reading data, preprocessing, computation, validation or plotting, including indirectly imported files. Link each file by its repository path using a relative Markdown link.
- Use a table with columns for **Figure**, **Python scripts and imported modules**, **Inputs and configuration**, **Command** and **Output file**. Distinguish scripts to run from modules they import. Group figures only when they share the same workflow, and identify each figure number and output filename.
- If several figures share prerequisites, list the shared Python files once in this section and explicitly reference that list in the relevant rows. List third-party dependencies in the environment setup. For a figure produced without Python, identify its actual source and reproduction method.
- Verify that every figure is covered, every linked file exists and the commands regenerate the stated outputs. Disclose any steps that could not be verified.

### Figure rules

- Number every plot, map, image, diagram and interactive figure. Put a caption beginning with **Figure N.** below each figure. Use one number for a multi-panel figure and label panels (a), (b) and so on.
- Cite each figure by number in the text. Give it descriptive alt text, readable labels and units. Identify the dataset, subset and processing stage shown in the caption. Link the generating code and supporting results with relative paths.
- Describe axes, units, direction, limits and linear or logarithmic scales. Explain what colors, lines, markers and overlays represent. For images and maps, specify the colormap, colorbar units and limits, clipping rule, interpolation and aspect ratio when relevant. State whether panels share a scale or are normalized independently.
- Keep filenames, dimensions, axes, color limits and normalization stable across comparable revisions. Explain any settings that differ across comparisons and how they affect what is visible.
- Inspect the rendered figures. Check for clipping, overlap, missing data, skipped or duplicated numbers and stale cross-references. Match figure numbers across formats.

## Keep the Markdown report synchronized

1. Run the analysis script and save the static figures and small CSV or JSON results. Investigate warnings and disclose those that affect data quality or the plotted results.
2. Write or update the `.md` report directly. Embed figures with relative Markdown paths. Keep implementation code and console output in the computation workflow. Routine reports require no Quarto, Jupyter, `.qmd` file or separate rendering step.
3. After each rerun, check the processing description, plot settings, reported values, tables, captions and README entry against the code, configuration and saved outputs. Verify units, rounding and comparison baselines. Automate checks for recurring numerical claims where practical. Describe what changed in the inputs, processing or display and which figures were affected.

### Optional formats

Use Quarto only when the requested deliverable benefits from it, such as a parameterized report or publication-quality PDF. Keep Quarto dependencies and rendering commands out of the default workflow. If a project uses Quarto to generate a particular report, edit its source and regenerate the corresponding Markdown so the two stay synchronized.

**HTML is opt-in for each task.** Routine analysis, revisions, scripts, build hooks and continuous integration must leave HTML and separate widgets untouched. A previous request does not carry over. If an older HTML snapshot is stale, identify it as such and point to current Markdown.

Only on explicit request, produce a self-contained companion HTML report from the same verified results. Preserve the Markdown version. Embed the required assets and offline-compatible equations. Use controls that answer a scientific question. Test the downloaded file offline and verify numerical agreement with the static report. Do not deploy a website unless explicitly authorized.

## Finish each analysis

1. Run the relevant tests and verify reported numbers against saved outputs. Check equations, captions, figure numbering, links and reproducibility. Correct failures when possible. Accurately report any unverified parts.
2. Update the README index. Review the diff and stage only the intended changes, including package code, tests, configuration, Markdown, figures, shareable results and any optional report source used. Preserve unrelated work.
3. **Commit each completed analysis or revision separately and immediately push it to `main`.** Include the analysis ID and a concise description in the commit message. Use `git push origin main` or the equivalent direct GitHub operation. Do not batch unrelated analyses or create an automatic branch or PR.
4. Verify the commit reached the remote. If permissions, conflicts or branch protection prevent the push, preserve the work and explain the blocker. Never force-push, bypass protections, discard user edits or silently switch to a pull request.
5. **After every report generation or update, start the final reply with a clickable GitHub link to each new or updated Markdown report.** Use the report title as the link text and the direct GitHub file view on `main` (or the branch the user requested). Verify that each link points to the latest pushed version. Include the link again on every revision, even if the URL is unchanged. If the push or verification failed, say so explicitly and do not present an older report as current.
6. Briefly summarize what was processed and plotted, what changed, which checks passed and any material limitations. Include the commit link separately and the HTML link only when requested.
