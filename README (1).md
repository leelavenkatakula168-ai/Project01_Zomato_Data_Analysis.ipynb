# Project 01 — Zomato Restaurant Data Analysis

**Environment:** Google Colab  
**Dataset used:** `archive.zip` supplied for this project; the ZIP contains `zomato.csv` plus supporting files.

## Objective
Inspect and clean the Zomato restaurant dataset, answer five EDA questions, create six chart types, report five data-backed insights, and provide a conclusion.

## Dataset summary from the uploaded file
- Rows: **9,551**
- Columns: **21**
- Missing values: **9**, all in `Cuisines`
- Exact duplicate rows: **0**
- Rows marked `Not rated`: **2,148** (**22.49%**)
- Most represented city: **New Delhi** (**5,473** records; **57.30%**)
- Most frequently listed cuisine: **North Indian** (**3,960** cuisine mentions)

## How to run in Google Colab
1. Download `Project01_Zomato_Data_Analysis.ipynb` and `archive.zip` from this project package.
2. Open https://colab.research.google.com/.
3. Select **File → Upload notebook** and upload the `.ipynb` file.
4. Select **Runtime → Run all**.
5. When the upload prompt appears, choose the original `archive.zip`.
6. The notebook extracts `zomato.csv`, runs the analysis, displays EDA tables and six visualizations, and saves CSV output files.
7. To keep the executed results, choose **File → Download → Download .ipynb** after all cells finish.

## Five EDA questions
1. Which cities have the most restaurant listings?
2. Which individual cuisines are listed most often?
3. What is the distribution of restaurant rating categories?
4. Do restaurants offering online delivery have different average ratings?
5. How do average ratings differ across price ranges?

## Six visualizations
1. Bar chart — top 10 cities by restaurant count.
2. Line chart — average rating by price range.
3. Histogram — positive aggregate rating distribution.
4. Scatter plot — customer votes versus aggregate rating.
5. Pie chart — online delivery availability.
6. Heatmap — correlation among numerical columns.

## Key results and five insights from the uploaded CSV
1. **City concentration:** New Delhi has 5,473 records, about 57.30% of all rows. Market comparisons should account for this concentration.
2. **Cuisine competition:** North Indian is the most frequent cuisine mention, with 3,960 listings/mentions in the exploded cuisine field. Restaurants may need a clear point of differentiation in this competitive category.
3. **Review coverage:** 2,148 listings (22.49%) are marked `Not rated`. Encouraging verified customer reviews could improve the amount of available feedback.
4. **Delivery and ratings:** the delivery-available group has an average rating of 3.25, compared with 2.47 for the no-delivery group. This is an association, not proof that delivery causes higher ratings.
5. **Price range and ratings:** price range 4 has the highest mean rating (3.82) among rated restaurants. Operators can use this as a descriptive benchmark, while considering the smaller sample size in that tier.

### EDA result snapshots
- Top cities: New Delhi 5,473; Gurgaon 1,118; Noida 1,080; Faridabad 251.
- Top cuisines: North Indian 3,960; Chinese 2,735; Fast Food 1,986; Mughlai 995.
- Rating categories: Average 3,737; Not rated 2,148; Good 2,100; Very Good 1,079; Excellent 301; Poor 186.
- Delivery average rating: No 2.47 (7,100 rated restaurants); Yes 3.25 (2,451 rated restaurants).
- Price-range average ratings: 1 → 2.00; 2 → 2.94; 3 → 3.68; 4 → 3.82.

## Cleaning decisions
- Standardized column names to lowercase snake_case.
- Removed exact duplicate rows (none were found).
- Trimmed whitespace from text fields.
- Filled the nine missing cuisine values with `Unknown`.
- Retained zero-rated records in the dataset, but excluded them from rating-average comparisons because their `Rating text` is `Not rated`.
- Did not compare raw average costs across countries/currencies.

## Conclusion
The uploaded Zomato data contains 9,551 restaurant listings across 21 fields. Listings are strongly concentrated in New Delhi, North Indian is the most frequent cuisine mention, and 22.49% of restaurants are marked Not rated. Average ratings differ across delivery and price groups. These are descriptive findings from this dataset and do not establish cause and effect.

## Submission checklist
- [ ] Run all notebook cells in Google Colab.
- [ ] Confirm all six charts appear.
- [ ] Save the executed `.ipynb` with outputs.
- [ ] Keep this README with the notebook.
- [ ] Upload both to a public GitHub repository.
- [ ] Set the Colab notebook sharing to **Anyone with the link can view**.
