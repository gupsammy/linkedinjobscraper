# LinkedIn Job Scraper

A web-based tool to scrape job postings from LinkedIn, filter them based on your criteria, and manage your job applications.

## Features

- Search LinkedIn jobs by title and location
- Filter by work type (Remote, Hybrid, On-site, or Any)
- Advanced filtering by keywords in title and description
- Track job applications (Applied, Interview, Rejected)
- Export results to CSV
- AI-powered cover letter generation (optional)

## Quick Start

### 1. Install Dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Run the Application

```bash
python app.py
```

### 3. Open in Browser

Visit **http://127.0.0.1:5001** in your web browser.

## How to Use

1. **Enter Search Criteria**
   - Job Title (required)
   - Location (optional - leave blank for global search)
   - Work Type (Any, Remote, Hybrid, On-site)
   - Time Range (Last 24 hours, week, or month)
   - Pages to scrape (25 jobs per page)

2. **Advanced Filters (Optional)**
   - Exclude words in title (e.g., "senior, manager, lead")
   - Exclude words in description (e.g., "clearance, sales")
   - Exclude specific companies
   - Include only jobs with specific words in title

3. **Click "Start Scraping"**
   - Wait 15-60 seconds for scraping to complete
   - View summary of scraped jobs
   - Browse, filter, and manage your job list

4. **Manage Jobs**
   - Mark jobs as Applied, Interview, or Rejected
   - Hide jobs you're not interested in
   - Export all jobs to CSV

## Configuration

All settings are configured through the web interface. For advanced users, you can edit `config.json` directly:

- `proxies`: HTTP/HTTPS proxy settings (to avoid LinkedIn rate limiting)
- `OpenAI_API_KEY`: For AI-generated cover letters (optional)
- `resume_path`: Path to your PDF resume for tailored cover letters (optional)

## Important Notes

- LinkedIn does not officially allow scraping. Use at your own risk.
- Consider using proxy servers to avoid getting blocked.
- The scraper automatically removes duplicate jobs.
- Jobs are stored in a SQLite database (`data/my_database.db`).

## Command Line Usage (Optional)

You can also run the scraper from the command line:

```bash
python main.py
```

This uses settings from `config.json` instead of the web interface.

## License

MIT License
