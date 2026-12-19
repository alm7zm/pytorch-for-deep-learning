# PyTorch for Deep Learning — My Learning Journey

My work from the [PyTorch for Deep Learning Professional Certificate](https://www.coursera.org/professional-certificates/pytorch-for-deep-learning) by **DeepLearning.AI**, taught by **Laurence Moroney**.

I'm currently learning PyTorch, and this repo records everything I do along the way: labs, assignments, notes in my own words, and my own projects.

## Progress

| Course | Status | Finished |
|---|---|---|
| 1. PyTorch: Fundamentals | 🟡 In progress | |
| 2. PyTorch: Techniques and Ecosystem Tools | ⬜ Not started | |
| 3. PyTorch: Advanced Architectures and Deployment | ⬜ Not started | |

## Learning log

One line per module, written when I finish it:

- **C1M1** — *(e.g. built my first neural network: predicting delivery time from distance)*

## What's where

Each course has 4 modules, and every module is laid out the same way:

```text
C1_Fundamentals/                          Course 1
└── M1_Getting_Started/
    ├── assignments/
    │   ├── 1_Simple_Neural_Network/
    │   │   ├── first_assignment.ipynb
    │   │   ├── helper_utils.py           this assignment's own helper
    │   │   └── data/                     this assignment's own data
    │   ├── 2_Activation_Functions/
    │   ├── 3_Tensors/
    │   └── 4_GRADED_Deeper_Regression/
    ├── projects/                         my own projects for this module
    └── notes.md                          what I learned, in my own words
C2_Techniques_and_Ecosystem/              Course 2, same layout
C3_Architectures_and_Deployment/          Course 3, same layout
```

Assignments are numbered in course order, and the last one in each module is the graded one. A `helper_utils.py` is only a placeholder until I start that assignment.

## Run it locally

Needs Python 3.13. It uses an NVIDIA graphics card if there is one.

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

Then open this folder in VS Code and choose **.venv** as the notebook kernel.

## Credits

Course content and lab notebooks © DeepLearning.AI. This repo is my personal study record.
