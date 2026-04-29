# SonarQube + GitHub Actions Sample (Python)

This project demonstrates how to run SonarQube code quality analysis automatically from GitHub Actions on every push and pull request.

## 1) Start SonarQube (local via Docker)

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community
```

Then open: `http://localhost:9000`

- Default login: `admin`
- Default password: `admin` (you will be asked to change it)

## 2) Create SonarQube Project + Token

1. Go to SonarQube dashboard.
2. Create a new local project.
3. Project key used in this repo: `sample-python-sonarqube`.
4. Generate a token and copy it.

## 3) Configure GitHub Secrets

In your GitHub repository settings, add these Actions secrets:

- `SONAR_TOKEN` = your SonarQube token
- `SONAR_HOST_URL` = your server URL
  - Local/self-hosted runner example: `http://localhost:9000`
  - Public server example: `https://sonarqube.your-domain.com`

## 4) Project Structure

- `app/calculator.py` simple Python logic
- `tests/test_calculator.py` minimal unit tests
- `sonar-project.properties` SonarQube scanner config
- `.github/workflows/sonarqube.yml` GitHub Actions CI workflow

## 5) Push to GitHub

```bash
git init
git add .
git commit -m "Add Python sample with SonarQube GitHub Actions workflow"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

This triggers the workflow automatically.

## 6) Verify Report

After workflow success:

1. Open SonarQube dashboard.
2. Open project `sample-python-sonarqube`.
3. Verify metrics: Bugs, Code Smells, Coverage, Maintainability.

## Notes

- Never store tokens in source files.
- `sonar-project.properties` intentionally avoids embedding credentials.
