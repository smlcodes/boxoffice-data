![healthchecks.io](https://healthchecks.io/badge/5db5179f-a059-425b-86f2-8fb9c6/rxjUdNU6.svg)

this will pull both [rebrand.ly/bookmyshow](http://rebrand.ly/bookmyshow) & [rebrand.ly/paytm-movies](http://rebrand.ly/paytm-movies) into `./store` folder using git

### how to use?

```
# install dependencies
sudo apt-get install git node(>= v14)
# clone this repository & install npm dependencies
cd <git_clone_path> && npm i
# generate report
node report.js bms/ptm date/movie <YYYY-MM-DD>/<movieName>
```

example cmd - `node report.js bms movie Kantara` will generate image table like given below

<img src="./store/weekly.png" />




# Documentation
# BoxOffice-BookMyShow Project Documentation

## Overview

**BoxOffice-BookMyShow** is a Node.js-based data scraping and analysis tool that tracks and analyzes box office performance data from Indian movie ticketing platforms, primarily BookMyShow (BMS) and Paytm Movies. The project collects historical booking data, generates reports, and creates visual representations of movie performance metrics.

## Project Purpose

This tool is designed to:
- Automatically scrape and track movie booking data from BookMyShow and Paytm Movies
- Store historical data in CSV format with Git version control
- Generate comprehensive reports and visualizations for movie performance analysis
- Track metrics like bookings, capacity, occupancy rates, and revenue estimates
- Post analysis reports to Reddit and integrate with Letterboxd for movie ratings

## Technology Stack

### Core Technologies
- **Runtime**: Node.js (>= v14)
- **Web Scraping**: Puppeteer with stealth plugins
- **Data Storage**: NeDB (embedded NoSQL database)
- **Version Control**: Git via simple-git
- **Image Processing**: Sharp, Canvas
- **Web Parsing**: Cheerio

### Key Dependencies
```json
{
  "puppeteer": "Web automation and scraping",
  "nedb-promises": "Embedded database for metadata",
  "simple-git": "Git operations for data versioning",
  "sharp": "Image processing and manipulation",
  "canvas": "Image generation for reports",
  "cheerio": "HTML parsing",
  "moment": "Date/time handling",
  "fast-csv": "CSV parsing",
  "snoowrap": "Reddit API integration",
  "letterboxd-client": "Letterboxd integration"
}
```

## Architecture

### Data Flow
1. **Data Collection**: Scrapes booking data from BMS/Paytm using Puppeteer
2. **Storage**: Saves raw data as CSV files in `./store/csv` directory
3. **Version Control**: Commits data to Git repository (github.com/hedcet/boxoffice)
4. **Metadata Indexing**: Syncs file information to NeDB for fast querying
5. **Analysis**: Processes CSV data to calculate metrics
6. **Visualization**: Generates PNG reports using Canvas
7. **Distribution**: Posts reports to Reddit and other platforms

### Directory Structure
```
boxoffice-bookmyshow/
├── config/              # Configuration modules
│   ├── env.js          # Environment variables
│   ├── git.js          # Git operations
│   ├── nedb.js         # Database configuration
│   ├── moment.js       # Date/time settings
│   ├── snoowrap.js     # Reddit API config
│   └── misc.js         # Utility functions
├── store/              # Data storage
│   ├── csv/            # CSV data files (git-tracked)
│   ├── data.json       # Movie metadata (images, etc.)
│   └── *.png           # Generated report images
├── day1.js             # Daily tracking script
├── weekly.js           # Weekly report generator
├── weekly.individual.js # Individual movie reports
├── reddit.js           # Reddit posting
├── letterboxd.*.js     # Letterboxd integrations
├── server.js           # Express server
└── package.json        # Dependencies
```

## Core Scripts

### 1. weekly.js
**Purpose**: Generates weekly box office reports with visual tables

**Features**:
- Aggregates data for 7-day periods
- Calculates occupancy rates and revenue estimates
- Creates image-based reports with movie posters
- Ranks movies by performance metrics

**Usage**:
```bash
node weekly.js
```

### 2. weekly.individual.js
**Purpose**: Generates individual movie performance reports

**Features**:
- Detailed per-movie analysis
- Day-by-day breakdown
- Visual charts and tables

### 3. day1.js
**Purpose**: Tracks opening day performance for movies

**Features**:
- Monitors first-day collections
- Posts updates to Reddit
- Compares with historical data

### 4. reddit.js / reddit.*.js
**Purpose**: Reddit integration for posting reports

**Features**:
- Automated posting to subreddits
- Formatted tables and discussions
- Community engagement

### 5. letterboxd.*.js
**Purpose**: Letterboxd platform integrations

**Variants**:
- `letterboxd.ml.js`: Malayalam movies
- `letterboxd.kbo.js`: Kerala box office
- `letterboxd.hits.js`: Hit movies tracking
- `letterboxd.ratings.js`: Ratings sync
- `letterboxd.reviews.js`: Reviews collection

### 6. server.js
**Purpose**: Express web server for API access

**Features**:
- Serves collected data via REST API
- Dashboard for viewing reports
- Real-time data updates

## Key Features

### 1. Data Collection
- **Automated Scraping**: Uses Puppeteer to navigate booking sites
- **Stealth Mode**: Bypasses detection using puppeteer-extra-plugin-stealth
- **Proxy Support**: Configurable proxy for geo-restricted content
- **Screen Recording**: Can record scraping sessions for debugging

### 2. Data Management
- **Git-Based Storage**: All CSV data is version-controlled
- **NeDB Indexing**: Fast metadata queries without parsing CSVs
- **Date-Range Queries**: Efficient filtering by date ranges
- **Movie Grouping**: Links different versions of same movie

### 3. Analytics
- **Occupancy Rates**: Booked seats / Total capacity
- **Revenue Estimates**: Price × Bookings calculations
- **Trending Analysis**: Week-over-week comparisons
- **Regional Breakdowns**: City-wise performance

### 4. Visualization
- **Image Reports**: Canvas-based table generation
- **Movie Posters**: Fetches and integrates poster images
- **Collages**: Multi-movie comparison views
- **Responsive Layouts**: Adapts to content size

### 5. Integration
- **Reddit**: Automated posting to movie communities
- **Letterboxd**: Cross-platform movie tracking
- **Health Checks**: healthchecks.io monitoring

## Configuration

### Environment Variables
```javascript
// config/env.js
{
  remote: "https://github.com/hedcet/boxoffice",  // Data repository
  qc: "http://localhost:3030",                     // Quality check server
  proxy: process.env.proxy,                        // Optional proxy
  local: "./store",                                // Local storage path
  executablePath: "path/to/browser",              // Browser for Puppeteer
  csvPath: "./store/csv"                           // CSV storage
}
```

### Database Schema
```javascript
// NeDB document structure
{
  id: "movie-identifier",
  name: "Movie Name",
  date: Date,
  group: "grouped-movie-id",  // For linking variants
  format: "2D/3D/IMAX",
  language: "Hindi/Tamil/etc"
}
```

## Data Format

### CSV Structure
```
City,Time(IST),Name,Language,Format,Booked,Capacity,Price
Mumbai,10:00 AM,Theater Name,Hindi,2D,150,200,₹250
Delhi,1:00 PM,Theater Name,Hindi,3D,180,220,₹350
```

### Metrics Calculated
- **Shows**: Total number of screenings
- **Booked**: Total tickets sold
- **Capacity**: Total available seats
- **Occupancy**: (Booked / Capacity) × 100
- **Revenue**: Sum of (Booked × Price)

## Usage Examples

### Generate Weekly Report
```bash
# Default: Last 7 days
node weekly.js

# Outputs: ./store/weekly.png
```

### Track Specific Movie
```bash
# Find movie in database
node weekly.js

# View individual performance
node weekly.individual.js
```

### Post to Reddit
```bash
node reddit.js
```

### Run API Server
```bash
node server.js
# Access at http://localhost:3030
```

## Installation

### Prerequisites
```bash
sudo apt-get install git
# Install Node.js >= v14
```

### Setup
```bash
# Clone repository
git clone <repository-url>
cd boxoffice-bookmyshow

# Install dependencies
npm install

# Configure environment
export proxy="http://your-proxy:port"  # Optional
export executablePath="/path/to/chrome"  # Optional

# Run initial sync
node weekly.js
```

## Data Sources

### BookMyShow (BMS)
- URL: rebrand.ly/bookmyshow
- Coverage: Pan-India theaters
- Update Frequency: Real-time

### Paytm Movies
- URL: rebrand.ly/paytm-movies
- Coverage: Major cities
- Update Frequency: Hourly

## Output Examples

### Weekly Report Format
```
┌─────────────────────────────────────────────────┐
│  Movie Name    │ Shows │ Occ% │ Revenue        │
├─────────────────────────────────────────────────┤
│  Movie A       │ 1250  │ 85%  │ ₹12.5 Cr      │
│  Movie B       │ 980   │ 72%  │ ₹8.2 Cr       │
│  Movie C       │ 750   │ 68%  │ ₹6.1 Cr       │
└─────────────────────────────────────────────────┘
```

### Visual Output
- Combines tabular data with movie posters
- Color-coded performance indicators
- Exported as PNG for social media sharing

## Monitoring

### Health Checks
- Integration with healthchecks.io
- Badge: ![status](https://healthchecks.io/badge/5db5179f-a059-425b-86f2-8fb9c6/rxjUdNU6.svg)
- Monitors script execution and data freshness

## Limitations & Considerations

1. **Rate Limiting**: Websites may block excessive requests
2. **Data Accuracy**: Depends on source website accuracy
3. **Legal**: Ensure compliance with terms of service
4. **Maintenance**: Website changes require script updates
5. **Storage**: CSV files grow over time (Git LFS recommended)

## Future Enhancements

- Machine learning predictions for box office performance
- Real-time dashboard with WebSocket updates
- Mobile app integration
- Advanced analytics (trends, correlations)
- Multi-country support

## Troubleshooting

### Common Issues

**Scraping Fails**
- Check browser executable path
- Verify proxy configuration
- Update Puppeteer stealth plugins

**Git Sync Errors**
- Ensure Git credentials are configured
- Check network connectivity
- Verify repository permissions

**Database Corruption**
- Delete NeDB files and re-sync
- Run integrity check scripts

## Contributing

This project tracks Indian box office data for analysis and reporting purposes. Contributions should focus on:
- Adding new data sources
- Improving scraping reliability
- Enhancing visualization quality
- Optimizing performance

## License

Check repository for license information.

---

**Version**: 1.0  
**Last Updated**: January 2025  
**Maintained By**: Project Contributors
