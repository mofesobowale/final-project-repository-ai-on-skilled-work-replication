[![Run Notebook](https://github.com/mofesobowale/final-project-repository-ai-on-skilled-work-replication/actions/workflows/run-notebook.yml/badge.svg)](https://github.com/mofesobowale/final-project-repository-ai-on-skilled-work-replication/actions/workflows/run-notebook.yml)

# Replication of Noy & Zhang (2023)

This project replicates the main results of:

* Noy, S., & Zhang, W. (2023). [Experimental Evidence on the Productivity Effects of Generative Artificial Intelligence](https://www.science.org/doi/10.1126/science.adh2586). *Science*, 381(6654), 187-192.

Noy and Zhang run a randomized experiment in which professionals complete two writing tasks and, between tasks, half are assigned to use ChatGPT. The paper finds that ChatGPT reduces 
the time taken, raises output quality, and compresses the grade gap between weaker and stronger writers.

## What the notebook does

`project.ipynb` replicates, in Python, the authors' Stata analysis:

1. Sample construction (N = 453) and Table 1 (balance across groups)
2. Effect on time taken
3. Effect on grades
4. Effect on inequality (change in the slope of task-2 on task-1 grades)
5. An extension: a robustness check of the time result using objective time measures instead of self-reported time
6. A critical assessment of the paper

### Key results

All results use the authors' final sample of 453 participants.

| Result | My replication | Published |
|---|---|---|
| Time effect (SD) | -0.746 | -0.75 (Figure 1A) |
| Grades effect (SD) | 0.410 | 0.41 (Figure 1B; the text of the paper says 0.45) |
| Control slope | 0.415 | 0.414 (Figure 2A) |
| Change in slope | -0.284 | -0.272 (Figure 2A; 0.012 difference unexplained) |

"Published" values are from the *Science* version of the paper (Noy & Zhang, 2023); the working paper (N = 444) reported 0.45 SD for grades.

## Data

The data come from the authors' public replication package on OSF: https://osf.io/xd7qw/. The raw files and the authors' original Stata code are in `data/noy_zhang/`. The authors' README and data dictionary are included there as a PDF.

## How to run

1. Create the environment: `conda env create -f environment.yml`
2. Activate it: `conda activate projects-student-template`
3. Open `project.ipynb` and run all cells, or run `pytest --nbmake project.ipynb`.

A GitHub Actions workflow runs the notebook from top to bottom on every push to `main`.
