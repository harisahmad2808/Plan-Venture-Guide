Collecting workspace informationHere's a detailed README for the Planventure API:

# Planventure API 🌍

A Flask-based REST API that powers the Planventure travel planning application. The API provides endpoints for user authentication and trip management with secure JWT-based authentication.

## Features

- 🔐 JWT Authentication
- 📍 Trip Planning & Management 
- 🗺️ Location Support
- 📅 Itinerary Generation
- 🔄 CORS Support

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- SQLite

## Installation

1. Clone the repository and navigate to the API directory:
```sh
cd planventure-api
```

2. Create a virtual environment:
```sh
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```sh
pip install -r requirements.txt
```

4. Create environment variables:
```sh
cp .env.example .env
```

5. Initialize the database:
```sh
python init_db.py
```

## Configuration

Update the .env file with your settings:

```env
SECRET_KEY=your-secret-key
JWT_SECRET_KEY=your-jwt-secret-key
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

## Running the API

Start the development server:

```sh
python app.py
```

The API will be available at `http://localhost:5000`

## API Endpoints

### Authentication

- **POST** `/auth/register` - Register a new user
- **POST** `/auth/login` - Login and receive JWT tokens

### Trips

- **GET** `/api/trips` - List all trips for authenticated user
- **POST** `/api/trips` - Create a new trip
- **GET** `/api/trips/<id>` - Get trip details
- **PUT** `/api/trips/<id>` - Update trip details
- **DELETE** `/api/trips/<id>` - Delete a trip

## Example Request

Creating a new trip:

```sh
curl -X POST http://localhost:5000/api/trips \
-H "Authorization: Bearer <your_jwt_token>" \
-H "Content-Type: application/json" \
-d '{
    "destination": "Paris, France",
    "start_date": "2024-01-15",
    "end_date": "2024-01-22",
    "latitude": 48.8566,
    "longitude": 2.3522
}'
```

## Project Structure

```
planventure-api/
├── app.py              # Application entry point
├── init_db.py          # Database initialization
├── requirements.txt    # Project dependencies
├── models/            # Database models
├── routes/            # API routes
└── utils/             # Utility functions
```

## Dependencies

Key packages used:

- `Flask` - Web framework
- `Flask-SQLAlchemy` - Database ORM
- `Flask-JWT-Extended` - JWT authentication
- `Flask-CORS` - CORS support

## Development

1. Make sure tests pass before committing
2. Update requirements.txt when adding new dependencies
3. Follow PEP 8 style guidelines
4. Update documentation for API changes

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, please check our SUPPORT.md guide.

## Security

For security concerns, please read our SECURITY.md document.