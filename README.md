# 🔗 URL Shortener

A lightweight URL shortening service built with **Python, Flask, PostgreSQL, Redis, and Docker**.

The application converts long URLs into short Base62-based codes, stores the mappings in PostgreSQL, and uses Redis for fast URL lookups.

Features

Shorten long URLs using Base62 encoding
PostgreSQL for persistent URL storage
Redis caching for fast redirects
IP-based rate limiting
Automatic cache miss fallback to PostgreSQL
Dockerized development environment
REST API built with Flask

## Tech Stack

- **Backend:** Python, Flask
- **Database:** PostgreSQL
- **Cache:** Redis
- **Containerization:** Docker, Docker Compose

## Architecture

```text
                         Client
                           │
                           ▼
                    ┌─────────────┐
                    │  Flask API  │
                    └──────┬──────┘
                           │
                ┌──────────┴──────────┐
                │                     │
                ▼                     ▼
          ┌───────────┐         ┌────────────┐
          │   Redis   │         │ PostgreSQL │
          │   Cache   │         │  Database  │
          └───────────┘         └────────────┘
