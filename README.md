# Coders of Delhi: Pure Python Data Science
Overview
This project explores and analyzes social network-style data about coders in Delhi, entirely using core Python (no third-party libraries). The data is stored and processed in JSON, and all logic—including cleaning, structural analysis, and recommendations—is implemented manually. This approach demonstrates how to manage, clean, and extract insights from complex data structures with pure Python, aiming to build a strong foundation for data science and algorithmic thinking.

Features
Data cleaning: Handles missing names, duplicate users/pages/friends, and removes inactive users through custom functions.

Network analysis: Identifies user connections (friends) and shared group interests via liked pages.

Recommendation systems:

People You May Know: Suggests new friends based on mutual connections.

Pages You May Like: Recommends pages to users based on their network’s interests.

JSON data handling: Reads, writes, and transforms structured data using only the Python standard library.

Project Structure
01_Data_Analysis.ipynb – Loads and describes the main dataset, provides user/page statistics and relationships.

02_cleaning_data.ipynb – Implements robust data cleaning: missing names, duplicates, and activity checks.

03_people_you_may_know.ipynb – Core logic for "people you may know" friend recommendations.

04_pages_you_may_like.ipynb – Logic to recommend new pages to users by shared interests.

01_data.json, 02_data.json, 03_massive_data.json – Sample and large datasets used throughout the project.

02_cleaned_data.json – Cleaned and deduplicated dataset.

Technologies Used
Python 3.x (no external libraries)

JSON (data storage and exchange)

Datasets
Typical structure:

Users: id, name, friends (list of user IDs), likedpages (list of page IDs)

Pages: id, name

The datasets range from small examples to a massive file with dozens of users and over 25 unique community pages.

Usage
Clone/download the repository and ensure all .ipynb and .json files are present.

Open Jupyter Notebooks (.ipynb) in a compatible Python 3.x environment.

Run each notebook step-by-step to review data loading, cleaning, and analysis logic.

Alternatively, execute each code section in a terminal-based .py script as needed.

Results
Cleaned user and page data with deduplicated, fully linked networks.

Friend and page recommendations that correctly leverage mutual connections or shared interests.

All steps explained for educational clarity, supporting learning and portfolio development.

Credits
Project inspired by CodeWithHarry’s data science tutorials and adapted for independent learning.

All code and comments written and modified by Astitva Suryavanshi.

License
This repository is for personal education and demonstration only. Dataset adapted from synthetic or open sample data.

Future Work
Add UI for interactive recommendations.

Compare pure Python approach with Pandas/NumPy versions.

Integrate error handling for more robust real-world usage.

Expand dataset or logic for deeper social graph analytics.

