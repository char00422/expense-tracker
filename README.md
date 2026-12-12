# Expense Tracker – Flask, Docker & CI/CD

A web-based Expense Tracker built using Python and Flask that allows users to record expenses, calculate total spending, and view category-wise expense summaries. The application is containerized using Docker and integrated with a GitHub Actions CI/CD pipeline that automates testing, Docker image building, and publishing to Docker Hub.

## Features

- Add expenses with title, amount, and category.
- View all recorded expenses.
- Calculate total expenditure.
- View category-wise spending summaries.
- REST API for adding and retrieving expenses.
- Health check endpoint.
- Automated testing using Pytest.
- Docker containerization.
- Automated CI/CD using GitHub Actions.

## Tech Stack

- **Backend:** Python 3.11, Flask
- **Frontend:** HTML, CSS
- **WSGI Server:** Gunicorn
- **Testing:** Pytest
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Image Registry:** Docker Hub

## Project Structure

```text
expense-tracker/
│
├── app.py
├── test_app.py
├── requirements.txt
├── Dockerfile
├── README.md
│
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Displays the expense tracker |
| POST | `/add` | Adds an expense through the web form |
| GET | `/api/expenses` | Retrieves expenses and total expenditure |
| POST | `/api/expenses` | Adds an expense through the API |
| GET | `/health` | Checks application health |

## Running Locally

**Prerequisites:** Python 3.11+ and pip.

**1. Clone the repository**

```bash
git clone https://github.com/char00422/expense-tracker.git
cd expense-tracker
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the application**

```bash
python app.py
```

**4. Access the application**

Open `http://localhost:5000` in your browser.

**5. Run automated tests**

```bash
pytest
```

## Running with Docker

**Prerequisite:** Docker installed and running.

**1. Build the Docker image**

```bash
docker build -t expense-tracker .
```

**2. Run the container**

```bash
docker run -d -p 5000:5000 --name expense-app expense-tracker
```

**3. Access the application**

Open `http://localhost:5000` in your browser.

## CI/CD Pipeline

GitHub Actions automates continuous integration and Docker image publishing whenever code is pushed to the `main` branch.

**Pipeline stages:**

1. Checkout the source code.
2. Set up Python 3.11.
3. Install project dependencies.
4. Execute automated tests using Pytest.
5. Authenticate with Docker Hub.
6. Build the Docker image.
7. Push the image to Docker Hub with the `latest` tag.

**Required GitHub Secrets:**

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

Configure these under **Repository → Settings → Secrets and variables → Actions**.

**Note:** The pipeline automates testing and Docker image publishing. Deployment to a live hosting environment is not currently configured.

## Automated Tests

The Pytest suite includes five test cases covering:

- Health endpoint response.
- Total expense calculation.
- Category-wise expense calculation.
- Adding expenses through the REST API.
- Rejection of invalid expense amounts.

## Future Enhancements

- Database integration for persistent storage.
- User authentication.
- Edit and delete expense functionality.
- Monthly and yearly expense reports.
- Cloud deployment.

## Limitations

Expenses are currently stored in an in-memory Python list. Data is not persistent and resets whenever the application restarts.

---

**Built with Python, Flask, Docker, Pytest and GitHub Actions.**
