# Myntra Review Scraper Project

## Project Detail/Summary

This project is a Myntra review scraper that allows users to extract and analyze customer reviews from the Myntra website. The scraper collects valuable information, such as product ratings, reviews, and user feedback, providing insights into customer sentiments and preferences.

## How to Setup Locally

To set up the project locally, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/PWskills-DataScienceTeam/myntra-review-scrapper.git
   cd myntra-review-scraper
   ```

2. Create a new conda environment and activate it
```bash
conda create -p ./env python=3.10 -y
#to activate the environment
conda activate ./env 
#or 
source activate ./env
```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Replace the environment variable in `.env` file
    Add the MongoDB environment variable in the `.env` file

4. Run the Flask application:
   ```bash
   python application.py
   ```

5. Access the application in your web browser at [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Dependencies

The project relies on the following dependencies:

- Flask: A Python web framework for building web applications.
- Flask-CORS: A Flask extension for handling Cross-Origin Resource Sharing (CORS).
- Selenium: A web automation tool used for scraping reviews from Myntra.
- BeautifulSoup4: A Python library for parsing HTML and XML documents.
- pandas: A data manipulation library for handling scraped data.

## Replacing chromedriver.exe with ChromeDriver Binary

The decision to replace `chromedriver.exe` with the `ChromeDriver binary pypi package` was made to provide better compatibility and flexibility across different operating systems. By using the binary, users can easily switch between operating systems without the need to manage different driver versions.

## Usage

1. Enter a product name you want to search for
2. Specify the number of products to scrape reviews from
3. Click "Search" to start scraping
4. The results will be displayed in a table format and also saved as `data.csv` in the project root directory

Feel free to explore the codebase and customize the scraper to suit your specific requirements. If you encounter any issues or have suggestions for improvement, please open an issue on the GitHub repository.

Happy scraping! 🕵️‍♂️🚀