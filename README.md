
# CPSC 368 Project  
## Comparing Oracle and MongoDB for Multi-Source Movie Analysis

This project was completed for **CPSC 368: Databases in Data Science**. It explores how movie-related data from multiple platforms can be integrated, analyzed, and queried using both a **relational database (Oracle)** and a **document-oriented database (MongoDB)**. The project also compares how naturally each system supports the same research questions and analytical workflow.


## Project Summary

The project combines cleaned movie data from **IMDb**, **Letterboxd**, and **Rotten Tomatoes** to study trends in ratings, genres, and studios. The same cleaned data is implemented twice: first in Oracle using a normalized relational schema, and then in MongoDB using a film-centered document structure designed to reduce joins and better fit the NoSQL model. 


## Research Questions

This project focuses on three main research questions:

1. **How do average movie ratings change over time across IMDb, Letterboxd, and Rotten Tomatoes?**
2. **Do emotionally positive genres receive higher audience ratings than fear-based genres?**
3. **Do larger studios show different average ratings and rating variability than smaller studios?**

These questions are implemented directly in the Oracle analysis script, which contains the final SQL queries used for analysis.


## Datasets Used

The project integrates cleaned movie data from three sources:

- **IMDb**
- **Letterboxd**
- **Rotten Tomatoes**

The Oracle workflow reads cleaned CSV files including `selected_letterboxd_movies.csv`, `selected_letterboxd_genres.csv`, `studios.csv`, `selected_movie_industry.csv`, and `selected_rotten_tomato_movies.csv`. 

The MongoDB loader uses the same cleaned data in CSV form and expects corresponding files inside a `data/` directory.


## Repository Structure

### Oracle / Relational Database Files

- **`build_oracle_database.py`**  
  Connects to Oracle, drops old tables, recreates the schema, reads the cleaned CSV files, filters the data, and inserts the records into Oracle. 

- **`run_oracle_analysis.py`**  
  Connects to Oracle, runs the project SQL queries, prints the result tables, and exports:
  - `query_a_results.csv`
  - `query_b_results.csv`
  - `query_c_results.csv` 

- **`requirements.txt`**  
  Lists the Oracle-side dependencies: `oracledb` and `pandas`. 

- **`README_oracle_code.md`**  
  Contains setup and run instructions for the Oracle scripts.

### MongoDB / NoSQL Files

- **`load_to_mongodb.py`**  
  Loads the cleaned CSV files into MongoDB using a **film-centered document structure**. It merges source data into documents in a `films` collection and includes helper logic for title normalization, source matching, genre summaries, and duplicate removal.

### Assignment / Project Documents

- **`4_Using MongoDB.pdf`**  
  Contains the Phase 4 requirements for MongoDB schema design, query implementation, and visualizations.

- **`CPSC 368_Group 14_Project_Research Paper.pdf`**  
  Contains the final paper requirements, including methodology, results, database comparison, and reflection.

## Database Design

### Oracle Schema

The Oracle implementation uses separate normalized tables for each major source and relationship:

- `Letterboxd_Movies`
- `Letterboxd_Genres`
- `Letterboxd_Studios`
- `IMDB_Movies`
- `Rotten_Tomatoes_Movies` 

This design supports structured SQL joins across sources and keeps the data separated according to relational design principles.

### MongoDB Schema

The MongoDB implementation uses a **film-centered document model** rather than recreating the relational schema table-by-table. The Phase 4 instructions explicitly require leveraging MongoDB’s document model and avoiding a direct copy of the Oracle table design.

Each film document is designed to combine information such as:

- title and release year
- ratings from multiple platforms
- genre information
- studio information
- source flags / source metadata
- computed genre summaries such as average genre score and category

This structure is intended to reduce joins and make analytical queries more natural in MongoDB. 


## Example MongoDB Document Structure

```json
{
  "title": "Movie Title",
  "release_year": 2005,
  "match_key": "movie title_2005",
  "ratings": {
    "letterboxd": {...},
    "imdb": {...},
    "rotten_tomatoes": {...}
  },
  "genres": [
    {"name": "Drama", "genre_score": 1},
    {"name": "Thriller", "genre_score": -2}
  ],
  "studios": ["Studio A", "Studio B"],
  "genre_summary": {
    "avg_genre_score": -0.5,
    "category": "fear_based"
  },
  "source_flags": {...}
}
````

This example reflects the film-centered structure described in the MongoDB loading script, where multiple sources are embedded into a single document instead of stored across many separate relations. 


## Technologies Used

* **Python**
* **Oracle Database**
* **MongoDB**
* **pandas**
* **oracledb**
* **PyMongo**

---

## How to Run

### 1. Prepare the cleaned data files

For the Oracle scripts, place these files in the same folder as the Python files:

* `selected_letterboxd_movies.csv`
* `selected_letterboxd_genres.csv`
* `studios.csv`
* `selected_movie_industry.csv`
* `selected_rotten_tomato_movies.csv` 

For the MongoDB loader, place these files inside the `data/` directory:

* `data/selected_imdb_movies.csv`
* `data/selected_letterboxd_genres.csv`
* `data/selected_letterboxd_movies.csv`
* `data/selected_rotten_tomato_movies.csv`
* `data/studios.csv` 

### 2. Install dependencies

For Oracle:

```bash id="8to9x"
pip install -r requirements.txt
```

For MongoDB:

```bash id="d8opg"
pip install pandas pymongo
```

The Oracle documentation lists `oracledb` and `pandas` as required packages.

### 3. Update credentials

Before running the scripts, replace the placeholder/example Oracle and MongoDB credentials in the Python files with your own credentials. The provided files include editable username/password fields for both systems.

### 4. Build and load the Oracle database

```bash id="y08s7"
python build_oracle_database.py
python run_oracle_analysis.py
```

This creates the tables, loads the cleaned data, runs the analysis queries, and exports the final CSV outputs.

### 5. Load the MongoDB database

```bash id="bn93p"
python load_to_mongodb.py
```

This builds the `films` collection using the transformed document structure. 

---

## Results

The project produces query results for all three research questions in Oracle, and the MongoDB implementation is intended to reproduce the same findings using MongoDB query operations and aggregation pipelines. The Phase 4 instructions also require at least one visualization per research question and emphasize that MongoDB results should be consistent with Oracle results.

Oracle results are exported as:

* `query_a_results.csv`
* `query_b_results.csv`
* `query_c_results.csv`

---

## Key Takeaways

This project highlights an important database design trade-off:

* **Oracle** provides a structured, normalized design that is strong for clear schema control and join-based analysis.
* **MongoDB** allows a more flexible, embedded structure that can reduce joins and better reflect multi-source film-centered data.

The final phase of the project asks for reflection on which system felt more natural for the data, which database made each research question easier to express, and what changes would make one system preferable over the other.

---

## Course Context

This repository is part of a multi-phase CPSC 368 course project involving:

1. data cleaning and preparation
2. Oracle relational implementation
3. MongoDB document implementation
4. technical comparison and research paper write-up

---

## Notes

* The Oracle Python deliverables were created by splitting the original notebook into the required submission files. 
* The MongoDB phase explicitly required students to use the same cleaned data as the Oracle phase while redesigning the schema to fit MongoDB’s strengths. 
* The final paper phase emphasizes clarity, focused technical writing, and reflection on the trade-offs between Oracle and MongoDB. 

