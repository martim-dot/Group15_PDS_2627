# What makes a music artist successful?

**Programming for Data Science (LCD) · 2026/2027 · Group 15**
Teachers: Carina Albuquerque and Dinis Gaspar

| Name | Student Number |
|---|---|
| João Umbelino | 20251309 |
| Mariana Monteiro | 20251290 |
| Martim Violante | 20251310 |
| Rafael Portela | 20251361 |

**GitHub repository:** https://github.com/martim-dot/Group15_PDS_2627

---

## About the project

This project analyses the **all-time most streamed artists** dataset (500 artists, as of 2026) to understand what is behind streaming success: who dominates, where artists come from, how genre, career length, artist type and collaborations relate to stream counts.

The work follows a full Data Science workflow and is organised in the three parts required by the project brief:

1. **Data Wrangling and Analysis:** cleaning the dataset and answering questions 1 to 5.
2. **Advanced Topic, Interactive Maps:** scraping each artist's birthplace or origin from Wikipedia (starting from the Main Page) and building interactive world maps.
3. **Data Science in Action:** new variables, a Peer Score, external data (Grammy and Latin Grammy winners, also scraped from Wikipedia) and an analysis of music scenes.

---

## Repository contents

| File | Description |
|---|---|
| `Group15_PDS_2627.ipynb` | Main notebook with all the code, explanations and results. |
| `artist_streams.csv` | Original dataset provided with the project. |
| `artist_locations.csv` | Birthplace/origin and coordinates of each artist, produced by our Wikipedia scraper (section 3.1). |
| `artist_grammys.csv` | Whether each artist has won a Grammy and/or a Latin Grammy, produced by our Wikipedia scraper (section 4.6). |
| `naturalearth_lowres/` | Natural Earth country shapes used in Map 3 (the same shapefile used in class). |
| `requirements.txt` | Python packages and versions used in the project. |
| `README.md` | This file. |

---

## How to run the notebook

1. Use **Python 3.14** and install the packages with the versions we used (the notebook also prints them in its first code cell):

   ```bash
   pip install -r requirements.txt
   ```

   | Package | Version |
   |---|---|
   | pandas | 3.0.5 |
   | numpy | 2.5.2 |
   | matplotlib | 3.11.1 |
   | seaborn | 0.13.2 |
   | plotly | 7.1.0 |
   | geopandas | 1.2.0 |
   | folium | 0.20.0 |
   | mapclassify | 2.11.0 |
   | selenium | 4.47.0 |
   | beautifulsoup4 | 4.15.0 |

2. Keep all the CSV files and the `naturalearth_lowres/` folder **in the same folder as the notebook**.
3. Run all cells from top to bottom (*Kernel → Restart & Run All*).

**About the web scraping:** scraping all 500 artists takes a long time, so the results are saved to `artist_locations.csv` and `artist_grammys.csv`. When these files exist, the notebook simply loads them and the whole notebook runs in a few seconds. To repeat the scraping, delete the CSV files; in that case Google Chrome must be installed, since Selenium opens a Chrome window and navigates Wikipedia.

---

## Notebook structure

| Section | Content |
|---|---|
| **1. Introduction** | Context, goals, libraries and their versions, data loading. |
| **2. Data Wrangling and Analysis** | Data quality (Q1) and questions 2 to 5, including three additional insights. |
| **3. Advanced Topic** | 3.1 Web scraping of birthplaces/origins and coordinates; 3.2 Three interactive maps. |
| **4. Data Science in Action** | 4.1 New variables · 4.2 Genres by era · 4.3 Peer Score · 4.4 Career length and collaborations · 4.5 Market regions · 4.6 Grammy winners · 4.7 Music capitals. |
| **5. Final Conclusions** | Summary of the main findings. |

---

## Methodology

### 1. Data cleaning
- **Empty last row:** the last line of the file only has an `Artist ID`, so it is skipped when reading the CSV.
- **Duplicates:** 10 fully duplicated rows (e.g. Linkin Park, Fleetwood Mac) were removed, leaving 500 unique artists.
- **Missing stream values:** instead of dropping rows or filling with the mean, they were **recalculated from the other columns**, using `Total = Solo + Collaborative` (exact for all 490 complete rows) and `Total = Lead + Feature` (used only to recover Lead and Feature streams).
- **Missing `Sex`:** all 22 missing values belong to groups, so they were assigned to a new category, `Band`, instead of the most frequent value.
- **Misspelling:** the genre `Sertanjeo` (9 Brazilian, Portuguese-speaking artists) was corrected to `Sertanejo`.
- **Inconsistent country:** `Scotland` (Calvin Harris and Lewis Capaldi) was merged into `United Kingdom`, since every other British artist is listed that way.
- **Data types:** `category`, `int16`, `float32` and `datetime64` were applied, reducing memory use by about **75%** (229.8 KB → 56.3 KB).

### 2. Web scraping (Selenium + BeautifulSoup)
Starting from the Wikipedia Main Page and its search bar, the scraper:
- finds each artist's page, trying common title variations such as *(singer)* or *(band)*;
- confirms the page belongs to a musician (infobox rows such as `Genres`, `Years active`, `Occupation`, or the first paragraph);
- reads the `Born` row (solo artists) or the `Origin` row (groups), then opens the place's page to read its coordinates;
- uses the country of origin from our dataset to choose between artists with the same name (for example, the British rapper Dave instead of a Dutch singer);
- waits for each page with `WebDriverWait` instead of fixed pauses, and only waits a fixed time when Wikipedia answers *too many requests*.

Result: an exact place was found for **491 of the 500 entries**. Kumaar and the Bee Gees have a page but no usable place, so they keep the coordinates of their country; Zé Neto & Cristiano, Mambo Kingz and Magenta have no matching English Wikipedia page; and 4 entries are not musicians (Disney, League of Legends, Die drei ???, Bibi Blocksberg), so they were not searched and are left out of the maps. The results were validated with the cases that failed in our first tests and with a random sample of 20 artists.

### 3. Interactive maps
- **Map 1, Artists around the world** (Plotly): one marker per artist, sized by total streams, with a hover showing the name, birthplace/origin, total streams, % of solo and collaborative streams, genre and language.
- **Map 2, Density of streams** (Plotly): a density map weighted by total streams, with an extra layer of points so each hot spot can be explored artist by artist.
- **Map 3, Most common genre by country** (GeoPandas + Folium): countries with at least 5 artists, coloured by their most common genre.

### 4. Data Science in Action
- **New variables:** `Career Length`, `Streams per Year`, `Artist Era`, `Streaming Years` (career years since Spotify's launch in 2008), `Market Region`, `Peer Score`, `Has Grammy`, `Has Latin Grammy` and `Music Scene`.
- **Peer Score:** an artist's total streams divided by the median of artists with the same genre and era, which makes artists from different genres and generations comparable.
- **External data:** Grammy and Latin Grammy winners, read from the categories of each artist's Wikipedia page.
- **Music scenes:** birthplaces less than 50 km apart are grouped into one scene (e.g. Compton with Los Angeles).

---

## Main findings

- **Profile of the Top 500:** Hip-Hop is the most common genre (115 artists), followed by Pop (102). The United States is the most common country (265 artists) and English, Spanish and Portuguese are the top 3 languages.
- **Out-of-date data:** 10 artists were last updated on 1 July 2025 and need an update (e.g. Quavo, Elvis Presley, SEVENTEEN).
- **Career length does not mean more streams** (Spearman ≈ 0). Newer artists accumulate streams much faster: about 1500 million per year for careers under 10 years, against about 180 million for careers of 40 or more years. Counting only the streaming years reduces, but does not remove, this gap.
- **Collaborations matter:** the typical solo artist gets about 61% of their streams from collaborations, against 8% for groups. Most artists collaborate more as guests than as hosts.
- **Success is concentrated:** Gini index of 0.36; the top 10% of artists hold about 31% of all streams. Reggaeton and Pop are the most unequal genres.
- **Solo artists outperform groups** (median difference of about 2100 million streams, permutation test p ≈ 0.01), but this depends on the genre: in Rock, groups have a higher median.
- **Geography:** streams are concentrated in the United States and the United Kingdom. New York, London and Los Angeles are the biggest music scenes, and the top 10 scenes hold 38% of the artists.
- **Awards:** Grammy winners have a higher median of streams and stand out more among their peers (25% have at least twice their peers' typical streams, against 11%), although this does not imply causation. R&B and Rock have the highest share of Grammy winners, while the Latin Grammys mostly reward Reggaeton and Latin artists.
- **Overall:** the most successful artists in our data are usually solo artists who started in the streaming era and collaborate often.

---

## Limitations

- The dataset only includes the **Top 500**, so every comparison is between artists who are already successful.
- Some groups (e.g. the 2020s era, or genres with few artists) are small, so their results should be read with care.
- Wikipedia data depends on how each page is written; a few artists have no page or no birthplace, and the Grammy information relies on page categories.

---

## Sources

- Project dataset: `artist_streams.csv`, provided by the course.
- Wikipedia: https://en.wikipedia.org/wiki/Main_Page (birthplaces, coordinates and Grammy categories).
- Natural Earth country shapes: https://www.naturalearthdata.com
- Spotify's launch year (2008), used for `Streaming Years`.
