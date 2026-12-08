# LoanPlus - Full-Stack Loan Application on AWS

A 3-tier web app where a user fills in a loan application form. The data is saved in a MySQL database.

## Architecture
```
Browser --> Nginx (Frontend EC2, port 80) --/api/--> Flask + Gunicorn (Backend EC2, port 5000) --> RDS MySQL (port 3306)
```
Each tier sits in its own subnet with its own security group. Only the frontend is public.

## Tech Stack
- Frontend: HTML, CSS, JavaScript, Nginx
- Backend: Python, Flask, Gunicorn, PyMySQL
- Database: AWS RDS MySQL
- Infrastructure: AWS CloudFormation (VPC, subnets, route tables, security groups), EC2, systemd

## Project Structure
```
frontend/        index.html, apply.html, styles.css, script.js
backend/         app.py, requirements.txt, schema.sql, .env.example
infrastructure/  network-cf.yml
docs/            deployment.md
```

## API
| Method | Path | Description |
|---|---|---|
| GET | `/api/health` | Health check |
| POST | `/api/apply` | Save a loan application (JSON) |

## Run locally (backend)
```bash
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
export DB_HOST=... DB_USER=... DB_PASSWORD=... DB_NAME=loanplus_db
python3 app.py
```

## Deploy on AWS
See [docs/deployment.md](docs/deployment.md).

## Security Notes and Future Improvements
- Use **fake data only**. Aadhaar (UID) and PAN numbers are stored as plain text, which is not acceptable for real data. Next steps: encryption, masking and HTTPS.
- Add HTTPS (Application Load Balancer or CloudFront with ACM).
- Move database credentials to AWS Secrets Manager.
- Add input validation for PAN, mobile and email formats.
- Automate deployment with a CI/CD pipeline (for example Jenkins or GitHub Actions).

## Author
Yash
