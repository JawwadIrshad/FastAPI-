### Installation

1. Clone the repository:
    ```bash
    git clone REPO_URL
    cd REPO_NAME
    ```

2. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

### Configuration

1. Set up your `.env` file with the necessary environment variables:
    ```env
    SECRET_KEY=your_secret_key
    DATABASE_URL=postgresql://username:password@localhost:5432/db
    ```
    Replace `your_secret_key` with a strong secret key. Update the database URL with your actual credentials and database name.

2. Configure PostgreSQL:
    Refer to the `manage_db.py` script for detailed instructions:
    ```bash
    python manage_db.py -h
    ```

### Running the Application

1. Start the FastAPI application:
    ```bash
    uvicorn app.main:app --reload
    ```
    Your application should now be running on [http://127.0.0.1:8000](http://127.0.0.1:8000).

### API Documentation

FastAPI automatically generates interactive API documentation. You can access it at:
- [Swagger UI](http://127.0.0.1:8000/docs)
- [ReDoc](http://127.0.0.1:8000/redoc)

### Database Management

Use the `manage_db.py` script for database-related operations. Here are some common commands:

- Create the PostgreSQL user:
    ```bash
    python manage_db.py --create-pg-user
    ```
- Drop the PostgreSQL user:
    ```bash
    python manage_db.py --drop-pg-user
    ```
- Create the database:
    ```bash
    python manage_db.py --create-db
    ```
- Drop the database:
    ```bash
    python manage_db.py --drop-db
    ```
- Create database tables:
    ```bash
    python manage_db.py --create-tables
    ```
- Reset the database (drop and create tables):
    ```bash
    python manage_db.py --reset-db
    ```

For a complete list of available commands, run:
```bash
python manage_db.py -h
```