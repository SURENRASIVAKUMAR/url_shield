# URL Shield 🛡️

URL Shield is a full-stack web application designed to check the safety of URLs, scan for malicious patterns, and provide an administrative dashboard to monitor scans and users.

## Tech Stack
- **Frontend**: React, Vite, TailwindCSS (optional), Chart.js
- **Backend**: Python, FastAPI, SQLAlchemy
- **Database**: MySQL (compatible with XAMPP or Docker)
- **Deployment**: Docker, Nginx

## Getting Started

### Prerequisites
- [Docker & Docker Compose](https://www.docker.com/) (Recommended)
- OR [XAMPP](https://www.apachefriends.org/) (if running MySQL locally) + Python 3.10 + Node.js 22+

### Running with Docker (Recommended)
1. Ensure your local port 3000 is free (the frontend will run here).
2. If you have XAMPP running MySQL on port 3306, the backend will automatically connect to it.
3. Run the following command in the root directory:
   ```bash
   docker-compose up --build -d
   ```
4. Access the application at **http://localhost:3000**
5. Access the API documentation at **http://localhost:8000/docs**

### Default Admin Account
The backend automatically seeds an initial admin account:
- **Email**: `admin@urlshield.com`
- **Password**: `admin123`

## Database Setup (without Docker)
If you prefer running the backend manually:
1. Create a database named `urlshield_db` in your MySQL server.
2. In the `backend/` directory, set your connection string in the `.env` file.
3. Start the FastAPI backend, and the tables (`scans`, `suspicious_keywords`, `users`) will be created automatically.

## Project Structure
- `/src` & `/public`: React Frontend source files.
- `/backend`: FastAPI Backend source files (routers, models, DB setup).
- `docker-compose.yml`: Services configuration.
