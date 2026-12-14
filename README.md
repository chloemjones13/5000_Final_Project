# What Makes a Pattern Popular?

DSAN 5000 final project by Chloe Jones. Uses a random sample of about 30,000 knitting and crochet patterns from the Ravelry API to find what drives a pattern's popularity.

Website: <https://chloejones.georgetown.domains/dsan-5000/>

## How to run

1.  Install dependencies:

    ```
    pip install pandas numpy matplotlib seaborn scipy scikit-learn duckdb requests python-dotenv
    ```

2.  Add a `.env` file in the project root with your Ravelry API credentials:

    ```
    RAVELRY_USERNAME=your_username
    RAVELRY_PASSWORD=your_password
    ```

    To create API keys follow directions [here](t https://www.ravelry.com/pro/developer)

3.  Run the notebooks in `technical-details/` in this order: data-collection, data-cleaning, eda, unsupervised-learning, supervised-learning. Please note data collection takes about 4 hours.

4.  Build the website with `./build.sh`

## Data

The data is not included in this repo. Running the notebooks saves it to `data/` (ignored by git). Ravelry also asks to not upload andy cleaned data.
