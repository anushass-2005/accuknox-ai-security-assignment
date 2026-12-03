# Technical Assessment: AI Security Engineer Trainee – AccuKnox
**Candidate:** Anusha S S   

---

## Problem Statement 1: Data Engineering & Python Proficiency

### 1. API Data Retrieval and Storage
- **Script File:** [`Problem_Statement_1/1_api_books_sqlite.py`](./Problem_Statement_1/1_api_books_sqlite.py)

#### Assumptions
- The external REST API endpoint returns a JSON array of book objects (e.g., `[{"title": "...", "author": "...", "publication_year": 2023}, ...]`) or a wrapped dictionary under a `"books"` key.
- A local SQLite database file (`books_catalog.db`) is created if it does not already exist.
- Duplicate records are prevented using a `UNIQUE` constraint on `(title, author)` alongside `INSERT OR IGNORE`.

#### Implementation
```python
import sqlite3
import requests

API_URL = "[https://api.example.com/v1/books](https://api.example.com/v1/books)"
DB_NAME = "books_catalog.db"

def fetch_books(url: str) -> list[dict]:
    """Fetch book records from an external REST API."""
    response = requests.get(url, timeout=10)
    response.raise_for_status()
    payload = response.json()
    return payload.get("books", payload) if isinstance(payload, dict) else payload

def init_db(conn: sqlite3.Connection) -> None:
    """Create the books table if it does not exist."""
    cursor = conn.cursor()
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS books (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            author TEXT NOT NULL,
            publication_year INTEGER,
            UNIQUE(title, author)
        )
    """)
    conn.commit()

def store_books(conn: sqlite3.Connection, books: list[dict]) -> None:
    """Insert retrieved books into SQLite while avoiding duplicates."""
    cursor = conn.cursor()
    records = [
        (b.get("title", "Unknown"), b.get("author", "Unknown"), b.get("publication_year"))
        for b in books
    ]
    cursor.executemany("""
        INSERT OR IGNORE INTO books (title, author, publication_year)
        VALUES (?, ?, ?)
    """, records)
    conn.commit()

def display_books(conn: sqlite3.Connection) -> None:
    """Query and print all stored books."""
    cursor = conn.cursor()
    cursor.execute("SELECT id, title, author, publication_year FROM books ORDER BY publication_year DESC")
    rows = cursor.fetchall()
    print(f"{'ID':<4} | {'Title':<35} | {'Author':<25} | {'Year':<6}")
    print("-" * 78)
    for row in rows:
        print(f"{row[0]:<4} | {row[1]:<35} | {row[2]:<25} | {str(row[3]):<6}")

if __name__ == "__main__":
    sample_data = [
        {"title": "AI Security Fundamentals", "author": "A. Sharma", "publication_year": 2025},
        {"title": "Zero Trust Architecture", "author": "E. Gilman", "publication_year": 2021},
        {"title": "Designing Data-Intensive Applications", "author": "M. Kleppmann", "publication_year": 2017}
    ]
    try:
        books_data = fetch_books(API_URL)
    except requests.RequestException:
        books_data = sample_data

    with sqlite3.connect(DB_NAME) as connection:
        init_db(connection)
        store_books(connection, books_data)
        display_books(connection)
