# Netflix TV Shows | Construct Day

**Content segmentation with K-Means and Ward hierarchical clustering**

Could a catalogue editor use metadata to shortlist TV shows for an international collection? I grouped **2,408 shows into six clusters** and compared two clustering methods to see which titles stayed together.

K-Means identified **66 shows** with an average of **3.5 listed countries per title**. Ward clustering grouped **65 of those 66 shows** together. Those 65 titles are a practical starting point for editorial review.

## Dataset

The source file, `netflix_titles.csv`, contains 7,787 titles across 12 columns. The analysis focuses on TV shows because their duration is recorded in seasons, while movie duration is measured in minutes.

| Selection | Titles |
|---|---:|
| Full catalogue | 7,787 |
| Movies excluded | 5,377 |
| TV shows | 2,410 |
| TV shows with a recorded maturity rating | 2,408 |

The raw TV subset contains 277 missing country entries. An unknown country count should be treated as missing information when interpreting the results.

## How the shows were grouped

I used Python, pandas and scikit-learn to prepare five features and compare the resulting groups.

| Feature | Source | What it captures |
|---|---|---|
| Seasons | `duration` | Length of the series |
| Release year | `release_year` | When the title was released |
| Maturity level | `rating` | Intended audience based on the content rating |
| Genre count | `listed_in` | Number of catalogue categories assigned |
| Country count | `country` | Number of countries listed for the title |

1. **Standardize the features.** I used `StandardScaler` to keep differences in numeric scale from dominating the distance calculation.
2. **Choose a working cluster count.** I compared K-Means inertia for one through eight clusters. The elbow plot suggested diminishing gains around six clusters, so I used six for interpretation.
3. **Profile the groups.** I compared average feature values and assigned descriptive labels to the clusters.
4. **Check agreement.** I cut the Ward hierarchy into six groups and compared title membership across methods. Cluster numbers are arbitrary, so the comparison uses shared titles.
5. **Test sensitivity.** I repeated K-Means without country count to see how much that feature influenced the grouping.

## Cluster sizes

| K-Means group, ranked by size | Shows | Share of titles |
|---|---:|---:|
| 1 | 1,059 | 44.0% |
| 2 | 592 | 24.6% |
| 3 | 511 | 21.2% |
| 4 | 137 | 5.7% |
| 5 | 66 | 2.7% |
| 6 | 43 | 1.8% |
| **Total** | **2,408** | **100.0%** |

The six profiles highlighted multi-genre shows, mature content, children's programming, long-running series, titles with several listed countries and a mixed group. These labels summarize patterns in the metadata. A title can share characteristics with several profiles.

## How much did country count matter?

| K-Means inputs | Cluster sizes, largest to smallest | Largest share |
|---|---|---:|
| All five features | 1,059 · 592 · 511 · 137 · 66 · 43 | 44.0% |
| Without country count | 602 · 594 · 536 · 487 · 133 · 56 | 25.0% |

Removing country count reduced the largest group's share by **19 percentage points**. The groups changed substantially even though the same titles and cluster count were used. The two rows rank groups by size, so matching positions do not imply matching membership.

The **65-of-66 overlap (98.5%)** is specific to the multi-country group. It shows agreement between two methods using the same features. It does not measure recommendation accuracy or establish that every cluster is equally stable.

## Editorial recommendation

Start with the 65 titles that both methods grouped together. Review the listed countries, languages and descriptions before choosing titles for an international collection. A country credit alone cannot establish which cultures a series portrays.

To evaluate audience interest, compare the curated collection with an existing collection using impressions, play starts and completion rates. The catalogue contains no viewing history, so the current analysis cannot estimate engagement.

## Reproduction notes

From the repository root, run the following commands in a fresh Python environment.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open [Netflix_TV_Shows.ipynb](Netflix_TV_Shows.ipynb) and run all cells alongside [netflix_titles.csv](netflix_titles.csv). The notebook maps maturity ratings, standardizes five features and runs K-Means with 10 initializations and a random seed of 42. The 277 missing country entries are flagged separately and filled with the observed median of one country for clustering. The flag is excluded from the model.

The raw catalogue counts can be checked with pandas. Place the CSV in the working directory and run the following code.

```python
import pandas as pd

titles = pd.read_csv("netflix_titles.csv")
shows = titles.loc[titles["type"].eq("TV Show")]
print(len(titles), len(shows), shows["rating"].notna().sum())
# 7787 2410 2408
```

The snippet checks input counts. For the clustering comparison, inspect the notebook’s final cross-tabulation and the sensitivity test without country count.

---

[Sarthak Gupta](https://github.com/sarthakgupta1903-ux) · [LinkedIn](https://www.linkedin.com/in/sarthakgupta2003)
