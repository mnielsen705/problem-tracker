# Problem Tracker

A personal tool for systematically identifying and tracking everyday problems to discover potential startup ideas.

## Purpose

This application helps capture friction points, inefficiencies, and frustrations encountered in daily life. By documenting these problems consistently, patterns emerge that can reveal underserved markets and viable business opportunities.

## Tech Stack

- **Framework**: Streamlit
- **Storage**: JSON file (problems.json)
- **Language**: Python

## Key Features

- Add problems with title, description, and frequency rating (1-5)
- View all logged problems in expandable list
- Frequency shown as fire icons for quick scanning
- Auto-saves to JSON file

## Project Structure

```
problem-tracker/
├── CLAUDE.md           # Project documentation
├── app.py              # Streamlit application
├── problems.json       # Problem data (created on first save)
├── requirements.txt    # Python dependencies
└── notes/
    └── journal.txt     # Original problem observations
```

## Development Notes

### Setup
```bash
pip install -r requirements.txt
streamlit run app.py
```

### Data Format
Problems are stored in `problems.json` as an array of objects:
```json
{
  "title": "Problem title",
  "description": "Details",
  "frequency": 3,
  "created": "2024-01-15T10:30:00"
}
```
