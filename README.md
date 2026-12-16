# Netflix-Dashboard

1. 🎬 Netflix Content Analytics: Viewership & Genre Performance Dashboard

An interactive Power BI dashboard built to explore a sample of Netflix content in India across genres and content types, focusing on titles, views, watch hours and completion rate.

2. Short Description / Purpose

The Netflix Content Analytics Dashboard is a single-page Power BI report that helps users analyse 163 title records across 10 genres, 2 content types (Movie and TV Show) and 1 market (India). It highlights total titles, total views, total watch hours and average completion rate, with genre and content type comparisons. It is intended for content strategists, programming teams, business analysts and Power BI learners.

3. Tech Stack
 
📊 Power BI Desktop – report creation and data visualization.
📁 Power Query – loads the Excel sheets, promotes headers and sets data types.
🧮 Aggregations – built-in Sum, Average, Count and Distinct Count (no custom DAX measures).
🔗 Data Modeling – Netflix Data is related to Content Type Summary and to an auto date table.
📗 Microsoft Excel – source file (Netflix_Content_Analytics_Dashboard_Data.xlsx).
📁 File Format – .pbix.

5. Data Source

One Excel workbook. The data is synthetic/sample data, not official Netflix analytics.

Table	Rows	Columns
Netflix Data	163	Title, Market, Genre, Content Type, Release Year, Release Date, Views, Watch Hours, Completion Rate (%)
Genre Summary	10	Genre, Titles, Views, Watch_Hours, Avg_Completion
Content Type Summary	2	Content Type, Titles, Views, Watch_Hours
Monthly Trend	22	Month (Jan 2022 – Oct 2023), Views, Watch Hours, Market
Read Me	11	Dataset notes

Release dates in the title data run from 2015 to 2025.

5. Features / Highlights
 
🎯 Six KPI cards: Total Titles, Total Views, Total Genres, Total Markets, Total Watch Hours and Average Completion Rate
🎚️ Two slicers: Content Type (dropdown) and Genre (list)
📊 Clustered bar chart: Genre Performance
🍩 Donut chart: Movie vs TV Show Viewership
📈 Line chart: Genre Viewership Trend
🎨 Netflix-themed red and dark background on a single 1920 × 1080 page

7. Business Problem

A streaming catalogue spans many genres and formats, and decision-makers need one view of what audiences watch.

Which genres get the most views?
How is viewership split between Movies and TV Shows?
How many titles, views and watch hours does the catalogue have?
How well do viewers complete the content?

8. Goal of the Dashboard

To give users a single view of content performance so they can spot strong and weak genres and support content planning decisions.

9. Walk-through of Key Visuals
 
KPI Cards: 163 titles, 3,000,000 views, 10 genres, 1 market, 3,750,000 watch hours and 68.95% average completion (average of the 10 genre averages).
Genre Performance (Clustered Bar): total views by genre, ranked high to low.
Movie vs TV Show Viewership (Donut): compares views by content type.
Genre Viewership Trend (Line): views across genres, sorted high to low. It compares genres and does not show change over time.
Slicers: filter by Genre or Content Type.

10. Business Impact & Insights
 
🏆 Top genres: Crime (553,304 views), Drama (500,462) and Action (384,755) make up about 48% of all views.
📉 Lowest genre: Sci-Fi, with 125,908 views from 7 titles.
🎥 Movies lead: 109 Movies earn 2,018,161 views (67%), while 54 TV Shows earn 981,839 (33%).
✅ Completion: Thriller is highest at 72.0% and Documentary lowest at 66.8%. The title-level average is 69.08%.
⭐ Most viewed title: The Railway Men (33,745 views in this sample).
⏱️ Most watch hours: Indian Predator: The Butcher of Delhi (37,379).
⚠️ Data note: Figures are illustrative and should not be read as real Netflix performance.

11. Screenshots / Demos

Dashboard Preview:-(https://github.com/abhishekydv-ins/Netflix-Dashboard/blob/main/Netflix_Dashboard.png)
