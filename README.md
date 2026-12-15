# Research project

This repository starts with instructions for an AI research assistant. [AGENTS.md](AGENTS.md) defines the analysis, reporting and Git workflow.

## Start a project

Choose **Use this template → Create a new repository** on GitHub. Select the appropriate visibility for the data. In the new repository, give your AI assistant the research question and input locations. If the assistant does not automatically load repository instructions, ask it to read `AGENTS.md` first.

Each completed analysis goes directly to `main`. Python scripts generate static figures and numerical results. Write each report directly in plain Markdown and number its figures starting at Figure 1. Emphasize the processing sequence, parameter values and how each figure was plotted. Keep observations brief and include scientific interpretation when requested. Quarto is optional. HTML, separate branches and pull requests require an explicit request. Reusable Python methods belong in the project package.

## Analysis index

On the first analysis, replace the setup text with the project title and objective. Maintain this section with a link to each Markdown report, its objective, the main processing steps and the quantities plotted.
