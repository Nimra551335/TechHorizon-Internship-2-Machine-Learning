# TechHorizon Internship – Machine Learning Projects

This submission includes **all 3 tasks** as Jupyter notebooks, optional Streamlit apps, and a short report.

## Structure
```
TechHorizon_Submission/
├─ task1_fake_news/
│  └─ task1_fake_news.ipynb
├─ task2_customer_segmentation/
│  └─ task2_customer_segmentation.ipynb
├─ task3_sentiment_imdb/
│  └─ task3_sentiment_imdb.ipynb
├─ docs/
│  └─ REPORT.md
└─ requirements.txt
```

## How to run
1. Create & activate a Python 3.9+ environment.
2. `pip install -r requirements.txt`
3. For each task, **either** place the dataset CSVs in the respective `./data` folder **or** enable Kaggle download by setting `USE_KAGGLE=True` in the notebooks and ensuring your Kaggle API is configured (`~/.kaggle/kaggle.json`).
4. Run the notebooks.

### Optional: Streamlit apps
- **Task 1:** `streamlit run streamlit_app_fake_news.py` (from inside `task1_fake_news/`)
- **Task 3:** `streamlit run streamlit_app_imdb.py` (from inside `task3_sentiment_imdb/`)

## Notes
- All models log evaluation metrics (accuracy, precision, recall, F1). Best models are saved in an `artifacts/` folder in each task directory.
- Clustering notebook includes elbow and silhouette heuristics and 2D PCA visualization.
