# Iris and Penguins: First Classifiers

**Course:** SE307 Programming with Python · Fall 2026–27  
**Topic code:** SE307-68 · **Working as:** Individual

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Mehmet Yusuf Hayırlı | 230201093 | @mehmetyusufhayirli |

## What the project does

This project trains and compares basic supervised classification models—**k-Nearest Neighbors (k-NN)** and **Decision Trees**—on two classic biological datasets: **Iris** and **Palmer Penguins**. It demonstrates the full machine learning workflow from exploratory visualization and missing-value cleaning to stratified train/test splitting, confusion matrices, and automated testing. In addition to the core requirements, it explores the effect of the hyperparameter $k$, demonstrates why feature scaling (`StandardScaler`) is critical for distance-based classifiers, and plots 2D decision boundaries.

## How to install and run

### Option A — Google Colab (Recommended)
1. Open `notebooks/project.ipynb` in Colab (**File → Open notebook → GitHub**, paste this repository's URL).
2. Click **Runtime → Restart and run all**.

### Option B — On your computer
```bash
git clone [https://github.com/](https://github.com/)mehmetyusufhayirli/se307-iris-penguins-classifiers.git
cd se307-iris-penguins-classifiers
python -m venv .venv
# Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

## Reports and video

- Report: This `README.md` together with [`notebooks/project.ipynb`](notebooks/project.ipynb)
- Presentation video (Google Drive): To be added
jupyter notebook notebooks/project.ipynb
