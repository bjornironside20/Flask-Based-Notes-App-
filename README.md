# Notes App Using Flask

A Flask-based CRUD (Create, Read, Update, Delete) Notes Application that enables users to manage notes efficiently. The project follows RESTful routing principles, uses SQLAlchemy ORM for database operations, and Jinja2 templating for dynamic content rendering.

## Features

- Create new notes
- View all notes
- Edit existing notes
- Delete notes
- SQLite database integration
- Responsive user interface
- RESTful application structure

## Tech Stack

### Backend

- Python
- Flask
- SQLAlchemy
- SQLite

### Frontend

- HTML5
- CSS3
- Jinja2 Templates

## Project Structure

```text
Notes-App-Using-Flask/
│
├── static/
│   └── style.css
│
├── templates/
│   ├── index.html
│   ├── add.html
│   ├── edit.html
│   └── base.html
│
├── app.py
├── requirements.txt
├── README.md
└── notes.db
```

## Installation and Setup

### Clone the Repository

```bash
git clone <repository-url>
```

### Navigate to Project Directory

```bash
cd Notes-App-Using-Flask
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

### Open in Browser

```text
http://127.0.0.1:5000
```

## Learning Outcomes

- Flask application development
- CRUD operations
- Database management using SQLAlchemy
- Template rendering with Jinja2
- Routing and URL handling
- Frontend-backend integration

## Future Improvements

- User Authentication
- Search Notes Feature
- Note Categories
- Dark Mode
- REST API Support

## License

This project is developed for learning and portfolio purposes.
