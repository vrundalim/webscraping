# Web Scraping

A Jupyter Notebook project that scrapes internship/job listings from [Internshala](https://internshala.com/jobs/) using Python, `requests` and `BeautifulSoup`, and organises the results into a structured Pandas DataFrame.

## Features

- Fetches the page HTML with `requests`
- Parses the HTML with `BeautifulSoup` (`lxml` parser)
- Extracts the following fields for every listing:
  - Company name
  - Job title
  - Location
  - Salary / stipend
  - Required skills
  - Requirements / about the job
- Cleans the raw text (removes extra whitespace, newlines and carriage returns)
- Combines everything into a Pandas DataFrame for easy analysis and export

## Tech Stack

- Python 3.x
- Jupyter Notebook
- requests
- BeautifulSoup4
- lxml
- pandas
- numpy

## Project Structure

```
webscraping/
├── webscraping.ipynb   # scraping code
├──intershala.csv
└── README.md
```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/vrundalim/webscraping.git
   cd webscraping
   ```
2. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS/Linux
   ```
3. Install the dependencies:
   ```bash
   pip install pandas numpy requests beautifulsoup4 lxml jupyter
   ```

## Usage

1. Start Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open `webscraping.ipynb`.
3. Set the target URL (the notebook is set up for Internshala):
   ```python
   url = "https://internshala.com/jobs/"
   ```
4. Run all cells in order. The final cells build a DataFrame:
   ```python
   df = pd.DataFrame({
       'Company_name': company_name,
       'Title': title,
       'Salary': salary,
       'Location': location,
       'Skills': skills,
       'Requirement': requirement
   })
   df.head()
   ```
5. To save the results, add:
   ```python
   df.to_csv("internshala_jobs.csv", index=False)
   ```
   
## Author

[Vrundali M](https://github.com/vrundalim)
