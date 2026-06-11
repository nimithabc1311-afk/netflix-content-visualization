# 🎬 Netflix Content Visualization Project

A data visualization project analyzing Netflix's content library to uncover trends in movies, TV shows, genres, ratings, and global content distribution.

## 📌 Project Overview

Netflix has thousands of titles across movies and TV shows. This project analyzes the Netflix dataset to answer:
- **What type of content dominates Netflix?**
- **Which genres are most popular?**
- **Which countries produce the most content?**
- **How has Netflix grown over the years?**
- **Who are the top directors on Netflix?**

## 📊 Dataset

- **Source:** [Netflix Titles Dataset](https://raw.githubusercontent.com/dsrscientist/dataset1/master/netflix_titles.csv)
- **Rows:** 8,807 titles
- **Features:** Title, Type, Director, Cast, Country, Date Added, Release Year, Rating, Genre, Duration

## 🔍 Key Findings

| Insight | Finding |
|---------|---------|
| **Content Split** | ~70% Movies, ~30% TV Shows |
| **Top Genre** | International Movies & Dramas |
| **Top Country** | United States |
| **Peak Year** | 2019 (most content added) |
| **Most Common Rating** | TV-MA (Mature Audience) |

## 📈 Visualizations

The notebook includes 8 key visualizations:
1. Movies vs TV Shows (Bar + Pie Chart)
2. Top 10 Genres on Netflix
3. Top 10 Countries Producing Content
4. Content Ratings Distribution
5. Content Added Per Year (Trend Line)
6. Content by Release Decade
7. Top 10 Most Prolific Directors
8. Genre vs Content Type Heatmap

## 📁 Project Structure

```
netflix-content-visualization/
│
├── netflix_content_visualization.ipynb   # Main Jupyter Notebook
├── README.md                              # Project description
└── plots/                                 # Saved visualizations
    ├── plot1_content_type.png
    ├── plot2_top_genres.png
    ├── plot3_top_countries.png
    ├── plot4_ratings.png
    ├── plot5_yearly_trend.png
    ├── plot6_decade.png
    ├── plot7_directors.png
    └── plot8_heatmap.png
```

## 🛠️ Technologies Used

- **Python 3.11**
- **Pandas** – Data manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualizations

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/netflix-content-visualization.git
   cd netflix-content-visualization
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Open the notebook:
   ```bash
   jupyter notebook netflix_content_visualization.ipynb
   ```

4. Run all cells (Kernel → Restart & Run All)

## 🎨 Design

All visualizations use Netflix's official brand colors:
- 🔴 **Netflix Red** `#E50914`
- ⚫ **Netflix Black** `#141414`
- ⚪ **Netflix Gray** `#808080`

## 💡 Conclusion

Netflix has built a globally diverse content library with a strong focus on mature, drama-driven content. The platform's rapid growth from 2015-2019 reflects its aggressive content acquisition strategy, with the United States and India being the dominant content producers.

---

*Project completed as part of Data Science Internship*
