# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Python-based LinkedIn job scraper that extracts job postings from LinkedIn's public job search pages, filters them based on user-defined criteria, stores them in a SQLite database, and provides a Flask web interface for managing job applications. The application includes OpenAI integration for generating tailored cover letters and resumes.

## Architecture

The application consists of two independent components that share a SQLite database:

**Scraper (`main.py`)**: Scrapes LinkedIn job listings using BeautifulSoup, filters based on keywords in title/description/company, detects job description language, removes duplicates, and stores results in SQLite. The scraper performs two-stage filtering: first on job card metadata (title, company, location), then after fetching full job descriptions.

**Web Interface (`app.py`)**: Flask application that displays jobs from the database, allows status tracking (applied/rejected/interview/hidden), and integrates with OpenAI to generate tailored cover letters and resumes from PDF resumes.

**Database Schema**: The SQLite database has two tables defined by `jobs_tablename` and `filtered_jobs_tablename` in config. Jobs table includes columns: title, company, location, date, job_url, job_description, applied, hidden, interview, rejected, date_loaded, cover_letter (added dynamically), resume (added dynamically).

## Configuration

All configuration is managed through `config.json` (use `config_example.json` as template). Key configuration sections:

- `proxies`: HTTP/HTTPS proxy settings (recommended to avoid LinkedIn rate limiting)
- `headers`: Request headers including User-Agent
- `OpenAI_API_KEY` and `OpenAI_Model`: For AI-powered cover letter/resume generation
- `resume_path`: Local path to PDF resume (single-column format recommended for better AI parsing)
- `search_queries`: Array of search objects with keywords, location, and f_WT (0=onsite, 1=hybrid, 2=remote, empty=any)
- `desc_words`: Keywords to exclude jobs based on description content
- `title_include`: Keep only jobs with at least one of these keywords in title (empty = no filter)
- `title_exclude`: Discard jobs with any of these keywords in title
- `company_exclude`: Blacklist companies
- `languages`: Array of language codes (e.g., "en") for job description language detection
- `timespan`: LinkedIn time filter (e.g., "r604800" = past week, "r84600" = 24 hours, format is "r" + seconds)
- `pages_to_scrape`: Number of LinkedIn search result pages per query
- `rounds`: Number of times to run all search queries (LinkedIn shows different results each time)
- `days_to_scrape`: Ignore jobs older than this many days

## Development Commands

### Setup
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Running the Application

1. **First time setup**: Create `config.json` from `config_example.json` template
2. **Run scraper** (must run before web interface to populate database):
   ```bash
   python main.py
   ```
   Optional: Specify custom config file:
   ```bash
   python main.py custom_config.json
   ```
3. **Run web interface**:
   ```bash
   python app.py
   ```
   Access at: http://127.0.0.1:5001 (note: runs on port 5001, not 5000)

### Database Management

The SQLite database is created automatically at the path specified in `config.json` (`db_path`). The web interface automatically adds `cover_letter` and `resume` columns if they don't exist (see `verify_db_schema()` in app.py).

## Key Functions and Workflows

### Scraper Workflow (main.py)

1. `get_jobcards()`: Iterates through search queries and pages, scrapes job card metadata (title, company, location, date, URL)
2. `remove_duplicates()`: Deduplicates based on (title, company) tuple
3. `find_new_jobs()`: Filters out jobs already in database (checks both jobs and filtered_jobs tables)
4. For each new job: fetch full job description from individual job URL
5. `remove_irrelevant_jobs()`: Final filtering based on description keywords, title includes/excludes, company excludes, and language detection
6. Split results: "approved" jobs go to `jobs_tablename`, filtered-out jobs go to `filtered_jobs_tablename`
7. `update_table()` or `create_table()`: Upsert into database

### Web Interface Routes (app.py)

- `/`: Displays search form for initiating scrapes
- `/results`: Displays all non-hidden jobs sorted by ID descending
- `/get_all_jobs`: JSON endpoint returning all jobs
- `/job_details/<id>`: Get single job details
- `/mark_applied/<id>`, `/mark_interview/<id>`, `/mark_rejected/<id>`, `/hide_job/<id>`: Update job status
- `/get_CoverLetter/<id>`: Generate cover letter using OpenAI (two-pass approach for refinement)
- `/get_resume/<id>`: Generate tailored resume using OpenAI
- `/run_scraper`: Execute scraper from web interface with form parameters
- `/export/csv`: Export all non-hidden jobs to CSV
- `/summary`: Display scraping results summary

### Important Implementation Details

**Job Deduplication**: Jobs are considered duplicates if they share the same job_url OR the same (title, company, date) combination (see `job_exists()` in main.py:218-224).

**Language Detection**: Uses langdetect library with safe fallback to 'en' if detection fails (see `safe_detect()` in main.py:94-98).

**Date Filtering**: Jobs are filtered by date in two places: LinkedIn's timespan parameter and post-scrape filtering using `days_to_scrape` (main.py:283).

**Proxy Support**: If proxies are configured in config.json, requests use them automatically (see `get_with_retry()` in main.py:21-35).

**OpenAI Integration**: Cover letter generation uses a two-step prompting approach (app.py:230-241) to first draft then refine for better quality.

## Known Issues and Limitations

- LinkedIn does not officially allow scraping; use at your own risk with proxy rotation recommended
- No UI functionality to reverse status changes (un-hide, un-apply); requires manual database updates
- Some jobs appear in scraper days after LinkedIn posting date (LinkedIn issue, not scraper issue)
- PDF resume parsing works best with single-column formats; two-column resumes may produce unpredictable AI results
- The app.py imports are set to use the legacy OpenAI API (openai.ChatCompletion.create) which may need updating for newer openai library versions
