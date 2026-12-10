
# Bola Marcada — Frontend

A web interface for the Bola Marcada application, built with JavaScript and TypeScript.

## Overview

This repository contains the frontend implementation of Bola Marcada.

The project represents the presentation layer of the application, complementing the backend API developed with FastAPI.

## Related Repository

- [Bola Marcada — API](https://github.com/thmsVDC/bola-marcada-api)

## Tech Stack

| Component | Technology |
| --- | --- |
| Programming languages | JavaScript, TypeScript |
| Styling | CSS |
| Package manager | Yarn |
| Backend integration | FastAPI |

## Architecture

The frontend and backend are maintained in separate repositories.

```mermaid
flowchart LR
    A[User] --> B[Frontend]
    B <-->|HTTP / JSON| C[Backend API]
    C <--> D[(Database)]
```

## Getting Started

### Prerequisites

- Git
- Node.js
- Yarn

### Installation

Clone the repository:

```bash
git clone https://github.com/thmsVDC/bola-marcada-frontend.git
cd bola-marcada-frontend
```

Install the dependencies:

```bash
yarn
```

### Run the Application

Start the development server:

```bash
yarn dev
```

Open the local URL displayed in the terminal.

## Backend Integration

To run the backend locally, follow the installation instructions available in the [Bola Marcada API repository](https://github.com/thmsVDC/bola-marcada-api).

The backend provides interactive API documentation through Swagger UI and ReDoc:

| Interface | URL |
| --- | --- |
| Backend API | http://127.0.0.1:8000 |
| Swagger UI | http://127.0.0.1:8000/docs |
| ReDoc | http://127.0.0.1:8000/redoc |

## Academic Context

Bola Marcada was developed as an academic project at the National Institute of Telecommunications (Inatel).

The project explores software engineering concepts such as:

- Web application development.
- Frontend and backend separation.
- API integration.
- Dependency management.

## References

- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [TypeScript](https://www.typescriptlang.org/)
- [Node.js](https://nodejs.org/)
- [Yarn](https://yarnpkg.com/)
