# xrwvm-fullstack_developer_capstone

**Repository name:** xrwvm-fullstack_developer_capstone

**Project name:** Best Cars Dealership — Full Stack Application Development Capstone Project

A full-stack web application for **Best Cars**, a national car dealership with branches across the United States. Visitors can browse dealerships, filter them by state and read customer reviews. Registered users can post their own reviews, and each review is automatically analysed for sentiment.

## Features

- **Static pages:** Home, About Us and Contact Us
- **User management:** register, log in and log out
- **Dealerships:** list all dealers and filter them by state
- **Dealer details:** each dealer's address and reviews, with a sentiment icon per review
- **Post a review:** logged-in users review a dealer, choosing the car make, model, purchase date and year
- **Admin site:** manage car makes and car models

## Architecture

| Component | Technology | Purpose |
|---|---|---|
| Web app and API gateway | Django (Python) | Pages, users, car models, and calls to the services below |
| Front end | React | Login, Register, Dealers, Dealer and Post Review pages |
| Dealers and reviews API | Node.js, Express and MongoDB | Stores and serves dealers and reviews |
| Database UI | mongo-express | Browse the MongoDB data |
| Sentiment analyser | Flask and NLTK on IBM Code Engine | Rates each review positive, neutral or negative |
| Deployment | Docker and Kubernetes | Runs the application and its services |
| CI | GitHub Actions | Lints Python (flake8) and JavaScript (JSHint) on every push |

## Project Structure

```
server/
├── djangoapp/          Django app: models, views, REST calls, microservices/ (sentiment analyser)
├── djangoproj/         Django project settings and URLs
├── frontend/           React app and static pages (Home, About, Contact)
├── database/           Express + MongoDB API, docker-compose with mongo-express
├── Dockerfile          Django application image
├── entrypoint.sh       Migrations and static files on container start
└── deployment.yaml     Kubernetes deployments and services
```

## Author

Balisa Finca
