# Projects Inspired by My Resume

This repository contains a collection of small, self‑contained projects that
demonstrate some of the technologies and problem domains I've worked with and
studied.  Each project is organised in its own folder and includes a brief
description, the core code, and instructions for running it.  Feel free to
explore the code, adapt it to your own needs, or use it as a starting point
for something more ambitious.

The projects included here are:

| Project               | Description                                                  |
|----------------------|--------------------------------------------------------------|
| **energy_forecasting** | Builds and trains a simple LSTM model to forecast synthetic
energy consumption time series data using Keras (TensorFlow).                      |
| **emotion_recognition** | Implements a basic 1‑D convolutional neural network in
PyTorch that classifies synthetic electrocardiogram (ECG) signals into
multiple emotional categories.                                                    |
| **knapsack_optimizer** | Demonstrates a classic dynamic programming solution to the
0/1 knapsack problem and shows how to recover the list of selected items.         |
| **admin_panel** | A lightweight Flask/SQLite CRM admin panel that lets you add,
edit and remove customer records through a web interface.                        |
| **eagle_group_site** | A responsive, static website for Eagle Group IT Solutions rebuilt from an existing B12 site.  In addition to familiar sections such as About, Services, Products and Contact, it features an Explore Projects section with individual project pages and interactive demos that illustrate key concepts without referencing source code. |

In addition to the source code, there is a set of polished HTML pages in
the `webpages/` folder.  These pages provide a friendly overview of each
project with decorative images, summaries, instructions and links back to
the code.

## How to Use

Each project folder includes its own `README.md` with more detailed
information and running instructions.  In general you can run any of the
projects with Python 3.  To install the Python dependencies for all projects
at once, you can use the following commands from the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Alternatively, if you only want to run one project you can install the
packages listed in its `README.md` individually.