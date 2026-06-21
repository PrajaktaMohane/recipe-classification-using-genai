# 🍽️ Recipe Classification Using Generative AI

## Overview

This project demonstrates how Generative AI can be used to classify recipes into different categories based on their ingredients. The application uses Python, Jupyter Notebook, and the OpenAI API to process recipe data stored in a CSV file.

## Features

* Load recipe data from a CSV file
* Classify recipes using prompt engineering
* Configure custom categories without changing the code logic
* Process multiple recipes using a loop
* Demonstrate reusable Generative AI patterns

## Categories

Examples of categories used:

* Healthy
* Vegetarian
* Non-Vegetarian
* Sweet

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* OpenAI API
* python-dotenv

## Project Structure

```text
recipe-classification-using-genai/
│
├── recipe_classification.ipynb
├── recipes.csv
├── .env
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/recipe-classification-using-genai.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Create a `.env` file and add your OpenAI API key

```env
OPENAI_API_KEY=your_api_key
```

4. Open Jupyter Lab and run the notebook

## Sample Output

```
Recipe: Pancakes
Category: Sweet

Recipe: Chicken Curry
Category: Non-Vegetarian

Recipe: Fruit Salad
Category: Healthy
```

## Learning Outcomes

* Prompt engineering
* Data processing with Pandas
* Working with CSV files
* Using OpenAI API with Python
* Building reusable Generative AI workflows

## Future Improvements

* Add recipe summarization
* Generate nutritional insights
* Build a Streamlit web application
* Support more recipe categories

## Author

Prajakta Mohane
