# AI usage

As allowed in the course, we used an AI coding agent. This file lists every use: who did what, and how the result was checked.
Commits made with the agent carry the line `Co-Authored-By: Claude`.

**Tool:** Claude Code (Anthropic), used by nickfoekel74-tech.

## Milestone 2 – Dataset

| Step | Who | What | How it was checked |
|---|---|---|---|
| Topic, research question, choice of sources | Team | Question „Where should Cologne invest in cycling infrastructure first?“, Unfallatlas + cycling network | – |
| Repository setup | nickfoekel74-tech | Clone, branch `milestone-2-dataset`, folder structure, `.gitignore`, virtual environment, `requirements.txt` | Reviewed by Claude Code; `.DS_Store` rule added by Claude Code |
| Exploring the cycling network | Claude Code | open.nrw was not reachable; found the same dataset on GovData, queried the WFS layers, columns and coordinate system | Results documented in the README (data sources, limitations) |
| Pipeline notebook `01_build_dataset.ipynb` | Claude Code | Draft of the whole notebook: download, cleaning, ID fix for 2019/2021, distance join, CSV export, figure | Notebook run from scratch; `assert` checks pass; 2,018 accidents in 2025 match a manual count |
| README (sources, cleaning steps, data dictionary, limitations, plan) | Claude Code | Draft | Data dictionary compared with the official column description (`DSB_Unfallatlas.pdf`) and the real CSV columns |
| Research questions | nickfoekel74-tech, based on suggestions by Claude Code | Claude Code suggested six candidate questions with the columns they need; nickfoekel74-tech chose three and phrased them in German; Claude Code translated them and added the definitions | Checked that every question can be answered with the dataset columns |
| Review and own changes to the notebook | nickfoekel74-tech | *open – will be filled in* | |
| World Café talking points | nickfoekel74-tech | *open – will be filled in* | |

Everyone presenting must be able to explain every line – the review step above is where this happens.
