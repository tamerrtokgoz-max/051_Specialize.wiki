## TED Ideas NLP & Web Scraping Project
* Project Description
This project is an end-to-end NLP (Natural Language Processing) pipeline designed to extract, process, and analyze intellectual content from the TED Ideas platform. By automating data collection via web scraping, the project transforms unstructured article data into structured insights, identifying key themes and word importance across various categories like Technology, Science, and Business.

* Key Features
Automated Scraping: Custom-built scraper using BeautifulSoup to fetch article titles and summaries from multiple pages and categories.
Advanced Text Preprocessing: Cleaning and preparing text data for NLP tasks.
TF-IDF Vectorization: Utilizing N-gram models (unigrams and bigrams) to determine the statistical importance of words.
Semantic Similarity: Implementing Cosine Similarity to find thematic relationships between different articles.
Interactive Visualization: Dynamic bar plots and charts to represent the most influential concepts within the TED ecosystem.

* Technical Stack
Data Collection: Requests, BeautifulSoup4
Data Analysis: Pandas, NumPy
NLP & ML: Scikit-learn (TfidfVectorizer, cosine_similarity)
Visualization: Matplotlib, Seaborn

* How it Works
Scraping: The script navigates through ideas.ted.com and extracts the content.
Analysis: The run_advanced_nlp function processes the combined text of titles and excerpts.
Insights: It generates a weight-based importance score for each word group, allowing us to see which topics are trending.

* Usage
The main logic is contained within the Jupyter Notebook. You can run the cells to:
Scrape fresh data from TED Ideas.
Generate a distribution chart of article categories.
Analyze key phrases using the TF-IDF algorithm.

<img width="1232" height="581" alt="image" src="https://github.com/user-attachments/assets/a88bef24-c54d-46ac-9323-2ec2da1f5983" />

<img width="1123" height="685" alt="image" src="https://github.com/user-attachments/assets/f2b75763-d0fe-4647-945a-3dc061a3185d" />

<img width="1811" height="610" alt="image" src="https://github.com/user-attachments/assets/6b0f25e2-e997-485c-b751-67cf7cfc34e5" />
