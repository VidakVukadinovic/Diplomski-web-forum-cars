# Car Forum – full-stack discussion platform (diploma thesis)

A forum for car enthusiasts to post, discuss and search cars, built as my bachelor's diploma thesis at the Faculty of Organizational Sciences, University of Belgrade.

## The product view

| | |
|---|---|
| **User** | Car owners and enthusiasts looking for practical answers and other people's experience |
| **Problem** | That knowledge is scattered across social media groups and old threads that are hard to search |
| **Bet** | A focused community, plus fast search and an AI assistant, gets people to an answer faster than scrolling |
| **What I'd measure next** | Share of searches that end in a click, time to first useful answer, how often the AI assistant is used and whether it gets a follow-up question |

## Features

- **Accounts:** registration, login, Google sign-in (OAuth 2.0) and password reset by email.
- **Roles:** regular users and admins; admins manage users and roles and see site statistics.
- **Posts and discussion:** posts with categories and image uploads, comments, likes, and a "My posts" page.
- **Full-text search** with Meilisearch: fast, typo-tolerant search across posts.
- **AI assistant:** a chat widget backed by a local LLM (Ollama) that answers questions in context, rate-limited to 30 requests a minute.
- **Notifications** when someone comments on or likes your post, or when a post or account is removed.
- **Automotive news feed** pulled from RSS sources.

## Tech stack

| Layer | Tools |
|---|---|
| Backend | PHP 8.2, Laravel 11, Laravel Sanctum (token auth), REST API |
| Frontend | React, React Router, Axios |
| Data | MySQL, Meilisearch |
| AI | Ollama (local LLM) |
| Auth | Google OAuth 2.0 (google/apiclient) |

## Architecture

```
React app (reactapp/)  ──REST/JSON──►  Laravel API (app/, routes/api.php)
                                         ├── MySQL       (users, roles, cars, posts, comments, likes)
                                         ├── Meilisearch (post search index)
                                         └── Ollama      (AI chat)
```

## Running locally

Requirements: PHP 8.2+, Composer, Node.js, MySQL, and optionally Meilisearch and Ollama.

```bash
# Backend
composer install
cp .env.example .env        # set DB_*, MAIL_*, GOOGLE_*, MEILISEARCH_*, OLLAMA_* values
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve

# Frontend
cd reactapp
npm install
npm start
```

## Team

Built by two people:

- **Vidak Vukadinović** ([@VidakVukadinovic](https://github.com/VidakVukadinovic)): Meilisearch search, the AI chat assistant, notifications, the admin statistics API, post likes, the news feed, password reset and role checks.
- **Iva** ([@ivvaaa](https://github.com/ivvaaa)): data models, migrations and seeders, the first API routes, and most of the React frontend (home, auth, post and comment pages, admin stats page, design).

A second version of the backend, rebuilt in Java Spring Boot, is in [Java-car-forum](https://github.com/VidakVukadinovic/Java-car-forum).
