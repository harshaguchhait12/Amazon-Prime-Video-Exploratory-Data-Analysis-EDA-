#  Amazon Prime Video – Exploratory Data Analysis (EDA)

##  Project Overview

This project focuses on **Exploratory Data Analysis (EDA) of the Amazon Prime Video dataset** using Python. The main objective is to analyze the content available on Amazon Prime Video, identify patterns and trends, and generate meaningful business insights through data visualization.

The analysis explores movies and TV shows based on their genres, release years, runtime, IMDb ratings, TMDb scores, age certifications, production countries, and audience engagement.

The project uses statistical analysis and different visualization techniques to understand the dataset and support data-driven business decisions.

##  Project Objectives

- Analyze the distribution of Movies and TV Shows.
- Identify popular genres and production countries.
- Understand content release trends over the years.
- Analyze IMDb scores and TMDb ratings.
- Examine runtime and TV show season distributions.
- Identify outliers and patterns in numerical variables.
- Explore relationships between ratings and audience votes.
- Generate actionable business recommendations.

##  Dataset Description

The dataset contains information about Amazon Prime Video titles and their associated metadata.

### Key Features

| Column | Description |
|---|---|
| type | Content type (Movie or TV Show) |
| release_year | Year of release |
| runtime | Duration of the title |
| seasons | Number of seasons |
| genres | Genre classification |
| age_certification | Age-based content classification |
| production_countries | Countries producing the content |
| imdb_score | IMDb rating |
| imdb_votes | Number of IMDb votes |
| description | Short description of the title |
| tmdb_popularity | Popularity score from TMDb |
| tmdb_score | TMDb user rating |

##  Technologies & Tools Used

- **Programming Language:** Python
- **Environment:** Jupyter Notebook / Google Colab
- **Libraries:**
  - Pandas – Data manipulation and analysis
  - NumPy – Numerical operations
  - Matplotlib – Data visualization
  - Seaborn – Statistical visualization
  - Plotly – Interactive visualizations

##  Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Loaded the data into a DataFrame.
- Examined the initial structure of the dataset.

### 2. Data Cleaning and Preprocessing
- Checked missing and null values.
- Examined duplicate records.
- Reviewed data types and inconsistencies.
- Prepared the dataset for exploratory analysis.

### 3. Exploratory Data Analysis (EDA)
- Examined numerical and categorical variables.
- Checked unique values for different features.
- Analyzed distributions and statistical patterns.
- Explored relationships between variables.

### 4. Data Visualization and Storytelling

Created different visualizations to identify meaningful patterns and business insights.

## Data Visualizations

The project explores the following visualization techniques:

| No. | Visualization | Analysis |
|---|---|---|
| 1 | Box Plot | IMDb score and runtime distribution |
| 2 | Histogram | Release year, runtime, seasons, and IMDb scores |
| 3 | Bar Plot | Content type, age certification, genres, and production countries |
| 4 | Comparative Visualization | Additional exploratory analysis |
| 5 | Scatter Plot | IMDb scores vs IMDb votes |
| 6 | Line Plot | Runtime vs release year |
| 7 | Line Plot | Seasons vs release year |
| 8 | Line Plot | IMDb score vs release year |
| 9 | Line Plot | TMDb score vs release year |
| 10 | Pie Chart | Movies vs TV Shows |
| 11 | Pie Chart | Age certification distribution |
| 12 | Additional Visualization | Exploratory analysis |
| 13 | Violin Plot | IMDb score distribution by content type |
| 14 | Correlation Heatmap | Correlation between numerical variables |
| 15 | Pair Plot | Multivariable relationship analysis |

## Key Insights

Based on the exploratory analysis:

1. **IMDb Ratings:** Most titles have IMDb scores between 5 and 8, indicating moderate to good audience reception.

2. **Content Distribution:** Movies represent the larger share of content compared with TV Shows.

3. **Genre Analysis:** Drama and Comedy are prominent genres in the dataset.

4. **Production Countries:** The USA and India are important content-producing regions in the analyzed dataset.

5. **Audience Engagement:** The scatter plot helps explore the relationship between IMDb ratings and audience votes.

6. **Runtime Trends:** Runtime varies across release years, reflecting changes in content formats and production trends.

7. **TV Show Seasons:** Older TV shows generally show higher season counts, while newer shows tend to have fewer seasons.

8. **Rating Trends:** IMDb and TMDb scores fluctuate across release years, suggesting variations in audience reception.

9. **Content Quality:** The violin plot helps compare the distribution of IMDb scores between Movies and TV Shows.

10. **Correlation Analysis:** The correlation heatmap helps identify relationships among numerical variables.

## Business Recommendations

Based on the EDA findings, the following recommendations can help improve content strategy:

- Focus on acquiring content from popular genres to attract a wider audience.
- Improve recommendation systems using genre preferences and rating patterns.
- Analyze audience engagement to identify high-performing content.
- Strengthen content acquisition strategies in major production regions.
- Maintain a balanced collection of Movies and TV Shows.
- Monitor content quality using IMDb and TMDb ratings.
- Use historical release trends to support future content planning.
- Improve data quality to ensure more accurate business analysis.

##  Conclusion

The Amazon Prime Video Exploratory Data Analysis project provided valuable insights into the platform's content distribution, popular genres, production countries, release trends, runtime, and audience ratings.

Using Python libraries such as Pandas, NumPy, Matplotlib, Seaborn, and Plotly, the project explored different variables through statistical analysis and data visualization.

The analysis demonstrates how EDA can transform raw data into meaningful insights, identify patterns, understand audience engagement, and support data-driven business decisions.

Overall, this project strengthened practical knowledge of Python-based data analysis, data visualization, statistical exploration, and business storytelling.

##  Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Data Manipulation
- Statistical Analysis
- Data Visualization
- Univariate, Bivariate and Multivariate Analysis
- Business Insights and Data Storytelling
- Python Programming

##  Project Structure

```text
Amazon-Prime-Video-EDA/
│
├── Amazon_Prime_EDA.ipynb
├── README.md
└── dataset.csv
```

*Note: Update the notebook and dataset filenames according to the files uploaded in your GitHub repository.*

##  How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/your-username/Amazon-Prime-Video-EDA.git
```

**Step 2:** Navigate to the project directory.

```bash
cd Amazon-Prime-Video-EDA
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Amazon_Prime_EDA.ipynb` and run the notebook cells.

---

## Author

**Harsha Guchhait**

Computer Science and Engineering | Data Science

**Areas of Interest:** Data Analytics, Data Science, Machine Learning, and Business Intelligence.

---

 If you find this project useful, feel free to star the repository!
