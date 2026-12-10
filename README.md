# Day 4 Assignment: Iris Dataset + Git Fork and Pull Request

MITS SIP 2026 · Repository: https://github.com/saranshgupta246-cloud/Day4sip

This assignment has two parts. In **Part A** you explore a real ML dataset (Iris) in a Jupyter notebook. In **Part B** you submit that notebook the way real teams do: fork, branch, push and Pull Request.

---

## Objective

By the end of this assignment you should be able to:

- Load a CSV dataset with **Pandas** and understand its structure (rows, columns, data types, missing values).
- Use **NumPy** arrays and Pandas **groupby** to summarise data.
- Draw simple plots and **read patterns from data** before building any model.
- Understand what a **classification problem** looks like in supervised learning and apply models. 
- Use **fork → branch → commit → push → Pull Request** to contribute to someone else's repository.

---

## About the Iris dataset

The Iris dataset is one of the most famous datasets in machine learning. It was introduced by the statistician R. A. Fisher in 1936.

| Item | Details |
| --- | --- |
| Rows | 150 flowers (50 of each species) |
| Target (label) | `Species`: Iris-setosa, Iris-versicolor, Iris-virginica |
| Features | `SepalLengthCm`, `SepalWidthCm`, `PetalLengthCm`, `PetalWidthCm` |
| Other column | `Id` (just a row number, not a feature) |
| ML task | **Classification**: predict the species from the four measurements |

- Dataset file in this repository: `Iris.csv`
- Kaggle page: https://www.kaggle.com/datasets/uciml/iris

---

## Part A: Notebook task

Create a Jupyter notebook named **`yourname_day4.ipynb`** (for example `saransh_day4.ipynb`). Every cell must run without errors.

**First cell (Markdown):** your full name, enrollment number and the date.

1. **Load the data.** Read `Iris.csv` with Pandas. Show `head()`, `shape` and the column names.
2. **Explore.** Use `info()`, `describe()` and `isnull().sum()`. Show how many flowers belong to each species with `value_counts()`.
3. **NumPy.** Take the four feature columns as a NumPy array. Print its shape and the mean and standard deviation of each feature (use `axis=0`).
4. **Group analysis.** Use `groupby('Species')` to find the mean of the four features for each species.
5. **Visualise.** Make at least three plots with Matplotlib or Seaborn:
   - a histogram of `PetalLengthCm`
   - a scatter plot of `PetalLengthCm` vs `PetalWidthCm`, coloured by species
   - a box plot of `SepalWidthCm` for each species
6. **Observations (Markdown cell, in your own words, 4 to 5 lines).** Which species is easiest to separate from the others? Which two species overlap? Which features separate the species best, and why do you think so?
7. **Bonus (optional).** Split the data 80/20 with `train_test_split`, train a KNN or Decision Tree classifier and print its accuracy.

---

## Part B: Git and GitHub task

1. **Fork** this repository to your own GitHub account.
2. **Clone** your fork and create a **branch with your own name**.
3. Add your notebook, **commit** and **push** the branch to your fork.
4. Open a **Pull Request** to this repository. Title it: `Day 4 - Your Name - Enrollment No.`

Commands:

```bash
git clone https://github.com/<your-username>/Day4sip.git
cd Day4sip
git checkout -b yourname
# copy yourname_day4.ipynb into this folder
git status
git add .
git commit -m "Added yourname Iris notebook"
git push origin yourname
```

Then open your fork on GitHub, click **Compare & pull request** and create the PR.

---

## Rules

- Add **only one file**: your own `yourname_day4.ipynb`.
- Do **not** edit or delete `README.md` or `Iris.csv`.
- Do **not** push to `main`. Work only on your own branch.
- Use your own work. Pull Requests are public and will be checked.
- Use the same email in Git as in your GitHub account so you appear as a contributor after your PR is merged.

---

## What to submit in the Google Form

1. Your **Pull Request link**.
2. A **Google Drive folder link** (view access) containing:
   - your `.ipynb` file
   - screenshots: your fork page, the successful push in the terminal, the open PR showing **Files changed**, and the merged PR

Name the files clearly, for example `1_fork.png`, `2_push.png`, `3_pr.png`, `4_merged.png`.

---

## Common problems

- **`permission denied` on push:** your laptop is using another GitHub account's saved login. On Windows run `cmdkey /delete:git:https://github.com`, push again and sign in with the account that owns your fork.
- **No "Compare & pull request" banner:** open your fork and click **Contribute → Open pull request**.
- **Conflict in your PR:** you probably edited a shared file. Add only your own notebook.
