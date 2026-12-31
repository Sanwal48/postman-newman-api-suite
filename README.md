# Postman + Newman API Test Suite

![CI](https://github.com/Sanwal48/postman-newman-api-suite/actions/workflows/ci.yml/badge.svg)
![Postman](https://img.shields.io/badge/Postman-Collection%20v2.1-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-6-orange)
![License](https://img.shields.io/badge/License-MIT-green)

REST API test suite for the public [JSONPlaceholder](https://jsonplaceholder.typicode.com) API, written as a **Postman Collection v2.1** and executed from the command line and CI with **Newman**. Every request validates **HTTP status**, **response latency**, **headers**, and **JSON schema / business rules**.

## What is covered

| Folder | Requests | Checks |
| --- | --- | --- |
| Posts | List, get by id, filter by user, create, update, patch, delete | Status codes, latency SLA, JSON schema, chained `postId` variable |
| Comments & Users | Nested comments, user profile | Schema, email format, nested address object |
| Negative cases | Unknown post id, unknown route | `404 Not Found` handling |

## Architecture

```
postman-newman-api-suite/
├── collections/jsonplaceholder.postman_collection.json   # requests + test scripts
├── environments/jsonplaceholder.postman_environment.json # baseUrl, SLA, sample ids
├── package.json                                          # Newman scripts (CLI, HTML, JUnit)
└── .github/workflows/ci.yml                              # Newman run + JUnit report
```

## Getting started

```bash
npm install
npm test              # CLI run with latency + schema assertions
npm run test:html     # also writes reports/newman-report.html
npm run test:ci       # CLI + JUnit XML (used by GitHub Actions)
```

You can also import the collection and environment into the Postman app and run them with the Collection Runner.

## CI

GitHub Actions installs Newman, runs the collection against the environment, publishes a JUnit report artifact, and fails the build if any assertion fails.

## Author

**Sanwal Farooq** — Lead SQA Engineer (Manual & Automation, AI-Powered QA)

- Portfolio: [sanwal48.github.io/qa-portfolio](https://sanwal48.github.io/qa-portfolio/)
- LinkedIn: [linkedin.com/in/sanwalfarooq](https://www.linkedin.com/in/sanwalfarooq/)
- GitHub: [github.com/Sanwal48](https://github.com/Sanwal48)

> Portfolio demo project built with public demo targets only. No company or client data is included.
