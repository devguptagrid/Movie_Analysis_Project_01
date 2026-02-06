# From Data to Box Office: A Producer’s Playbook for Profitable Movies
By- Devanshu Gupta

## Project Overview

This project analyzes movie industry data to support data-driven investment decisions from a producer’s perspective. The goal is to understand how factors such as **genre, runtime, story themes (keywords), and audience ratings** influence a movie’s profitability and commercial success.

The analysis is framed as a narrative where a producer uses insights from data to decide what type of movie to invest in, and how marketing strategy affects final outcomes.

## Objectives

1. Identify high-performing genres based on profit trends

2. Determine the optimal runtime for profitable movies

3. Align genre choices with runtime suitability

4. Discover story keywords associated with strong audience and revenue performance

5. Validate whether audience ratings alone drive box office success


## Dataset Overview

This project uses multiple movie-related datasets obtained from kaggle (The Movie Dataset) to capture different aspects of movie performance, ranging from financial outcomes to audience perception and storytelling elements.
### Datasets Used:
1. movies_metadata.csv – Core movie information including genres, runtime, revenue, and release year, budget, language, overview, title, production company etc. for 45k+ movies

2. ratings_small.csv – Per audience ratings for multiple movies 

3. keywords.csv – List of story-related keywords associated with each movie for 45k+movies

4. links.csv – Mapping between different movie IDs to ensure consistent merging across datasets.

5. credit.csv – Contains cast and crew information for 45k+ movies

To fulfill the current objective of guiding a producer’s investment decisions, only the **movie metadata and keywords datasets** were required. Additional datasets can be integrated in future work to explore broader objectives and deeper industry insights beyond the scope of this analysis.

## Folder Structure

```text
├── Data/
│   ├── Cleaned_data/
│   │   ├── keywords_clean.csv
│   │   ├── links_clean.csv
│   │   ├── movies_metadata_clean.csv
│   │   └── ratings_agg.csv
│   └── Raw_data/
│       ├── credits.csv
│       ├── keywords.csv
│       ├── links_small.csv
│       ├── movies_metadata.csv
│       └── ratings_small.csv
├── Notebooks/
│   ├── Data_analysis/
│   │   ├── Analysis_1.ipynb
│   │   ├── Analysis_2.ipynb
│   │   ├── Analysis_3.ipynb
│   │   ├── Analysis_4.ipynb
│   │   └── Analysis_5.ipynb
│   └── Data_cleaning/
│       ├── keywords.ipynb
│       ├── link_small.ipynb
│       ├── movie_metadata.ipynb
│       └── rating_small.ipynb
├── Report/
│   └── From Data to Box Office.pdf
├── .gitignore
├── README.md
└── requirements.txt
```


## Key Analyses

1. Genre Selection – Identifying genres with high profit potential and lower competition

2. Optimal Runtime – Finding runtime ranges associated with better performance

3. Genre–Runtime Alignment – Selecting genres that naturally fit optimal runtimes

4. Keyword Analysis – Identifying story themes linked to strong ratings and revenue

5. Marketing Insight – Showing that ratings alone do not determine box office success

## Key Insights

1. Horror emerged as a strong investment choice due to profitability and runtime alignment

2. Movies around 100 minutes tend to perform better

3. Story themes like wizard, society, rebellion, and bravery show strong overall performance

4. High audience ratings help, but marketing, reach, and timing are equally important

## Future Scope

1. Integrate cast and crew datasets to analyze the impact of actors and directors on movie performance.

2. Incorporate additional datasets to examine other factors influencing movie success, such as audience engagement patterns and marketing-related signals.
