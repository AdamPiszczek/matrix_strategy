# **TASK: Extending the Weekly Scraper workflow with new cities**

## **Task Objective**

The objective of the task is:

1. Understand the **matrix strategy** mechanism in GitHub Actions, available from https://github.com/marcin119a/ci_cd_demo/blob/main/.github/workflows/scraper.yml
2. Extend the existing **Weekly Scraper** pipeline
3. Add new cities to the data scraping process
4. Run the workflow and verify the automatic saving of results.

This task simulates working with a real **Data Engineering Pipeline**.

---

# **Starting point – given workflow**

You have the following workflow:

```yaml
name: Weekly Scraper

on:
workflow_dispatch:

jobs:
run-scraper:
runs-on: ubuntu-latest
strategy:
fail-fast: false
matrix:
include:
- city: Lodz
pages: 8
- city: Krakow
pages: 10
```

Workflow:

* runs the scraper for cities from the matrix strategy,
* generates CSV files,
* saves them as artifacts,
* and then commits the new data to the repository in the `commit-changes` job.

--

# **Your task**

## **1. Add three new cities to the workflow**

Expand the section:

```yaml
matrix:
include:
- city: lodz
pages: 8
- city: krakow
pages: 10
```

The following cities:**

* `wroclaw`
* `gdansk`
* `sopot`

Each city must have a specific number of pages to scrape:

Example:

```yaml
- city: wroclaw
pages: 12

- city: gdansk
pages: 10

- city: sopot
pages: 6
```

Expected result:
The workflow will run the scraper **five times** — once for each city.

---

## **2. Make sure the scraper supports new cities**

After executing the task, the workflow should generate the following files:

```
data/ogloszenia_lodz.csv
data/ogloszenia_krakow.csv
data/ogloszenia_wroclaw.csv
data/ogloszenia_gdansk.csv
data/ogloszenia_sopot.csv
```

---

## **3. Run the workflow manually**

Go to:

**GitHub → Actions → Weekly Scraper → Run workflow**

Expected behavior:

* 5 parallel jobs will be created (matrix strategy),
* each job will generate the `data-city` artifact,
* the `commit-changes` job will download the files and upload them to the repo.

---

## **4. Verify the result in the repository**

After the workflow completes:

* new CSV files should appear in the `data/` directory
* a commit like this should be made:

```
Update scraped data for all cities [YYYY-MM-DD HH:MM:SS]
```

# BONUS (optional points)

1. Add **validation**, e.g., checking the number of rows in the CSV.
2. Merge all files into a single `all_offers.csv`.
3. Save the data in a separate `data-history` branch as well.

---

If you want, I can use this as a basis to prepare:

* **presentation slides**,
* **architecture diagram of this pipeline**,
* **a "beginner" or "advanced" version of this task**.