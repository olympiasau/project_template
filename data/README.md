# Project data

Files we committed:

* awards_v2.csv: Oscar, Golden Globe and SAG nominees and winners for film years 2000-2025, scraped from Wikipedia.
* imdb_title_clean.parquet: cleaned IMDB movie titles.
* imdb_name_clean.parquet: cleaned IMDB people.

Wikipedia (Oscars, Golden Globes, and SAGs)
* Source: Wikipedia (https://en.wikipedia.org), CC BY-SA 4.0. The pages are the Oscar, Golden Globe and SAG (Actor Awards) pages for Best Picture / Best Cast and the acting categories, listed in PAGES in the notebook.
  
* Accessed: scraped on Oct, 30 2026 with pandas.read_html and requests (the scraper cell in the notebook). The result is saved as awards_v2.csv, which is what our results use.

* To recreate: set REFRESH_SCRAPE = True in the scraper cell and run it. Wikipedia changes over time, so a new scrape may differ slightly.

IMDB
* Source: IMDb non-commercial datasets (https://developer.imdb.com/non-commercial-datasets/), used here for a course project.

* Accessed: downloaded on Oct, 30 2026 from that page. Files used: title.basics.tsv.gz and name.basics.tsv.gz. We did not commit them because they are too large for GitHub. We committed the cleaned versions only.

* To recreate: download the two files into this folder and run the notebook. The "Clean IMDB" cells rebuild the two parquet files. If the raw files are missing, the notebook uses the committed cleaned files.
