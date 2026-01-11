# Late Show Application

A Flask-based application for managing late show content.

## Installation

1. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Running the Application

```bash
python run.py
```

## Project Structure

```
lateshow-dominic-kimani/
├── server/
│   ├── app.py         # Main application factory
│   ├── config.py      # Configuration settings
│   ├── models.py      # Database models
│   ├── routes.py      # API routes
│   ├── seed.py        # Database seeding
│   └── __init__.py    # Package initialization
├── migrations/         # Database migrations
├── challenge-4-lateshow.postman_collection.json
├── requirements.txt
├── README.md
└── run.py
```

