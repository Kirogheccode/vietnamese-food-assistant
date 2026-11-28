# Architecture

Flask serves Jinja templates and JSON endpoints. Browser JavaScript sends requests to the same Flask app, which reads local data and calls external services. See the [feature guide](docs/FEATURES.md) for user flows and the [README](README.md) for local setup and test commands.

## From a dish photo to restaurant recommendations

In Restaurant mode, the browser uploads the photo to `POST /api/predict`. The image recognition module sends it to Gemini 2.5 Flash. The browser adds the returned `food_name` to the user's text and sends a second request to `POST /api/chat` with Restaurant mode selected. [Browser code](Web/static/js/script.js) · [Flask routes](Web/app.py) · [Image recognition](Web/FoodRecognition.py)

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Flask
    participant G as Gemini
    participant A as Geoapify
    participant S as SQLite catalog

    B->>F: POST /api/predict with a dish photo
    F->>G: Send the photo and recognition prompt
    G-->>F: Predicted dish name
    F-->>B: food_name
    B->>F: POST /api/chat with dish name, query, and mode
    F->>G: Extract cuisine, location, and budget
    G-->>F: Search fields
    opt The query names a location
        F->>A: Geocode the location
        A-->>F: Coordinates if found
    end
    F->>S: Read restaurant records
    S-->>F: Candidate records
    F->>F: Filter by dish and rank candidates
    F->>G: Send ranked candidates and query
    G-->>F: Explanation and recommended restaurants
    F-->>B: reply and food_data
```

When coordinates are available, the SQLite query limits the search to a bounding box around the location. The chatbot matches the dish against restaurant names, sorts by rating and then distance, and passes up to 100 candidates to Gemini. The diagram shows a search with matches. When there are no matches, the search handler returns plain text. The caller tries to read structured fields from that text, so the request can end with HTTP 500. [Recommendation code](Web/Search_Clone_2.py)

## From street addresses to a driving route

The map page sends `origin` and `destination` to `POST /api/find_path`. Goong geocodes the origin. Flask looks up the destination by its exact address in the SQLite catalog and calls Goong if it finds no stored coordinates. OpenRouteService computes the driving route, and Leaflet draws the returned GeoJSON geometry and marks both endpoints. [Map page](Web/templates/map.html) · [Routing code](Web/Routing.py)

```mermaid
sequenceDiagram
    participant B as Browser and Leaflet
    participant F as Flask
    participant G as Goong
    participant S as SQLite catalog
    participant O as OpenRouteService

    B->>F: POST /api/find_path with origin and destination
    F->>G: Geocode the origin address
    G-->>F: Origin coordinates
    F->>S: Look up the exact destination address
    S-->>F: Stored coordinates if found
    opt The catalog has no destination coordinates
        F->>G: Geocode the destination address
        G-->>F: Destination coordinates
    end
    F->>O: Request a driving route between the two points
    O-->>F: GeoJSON route geometry
    F-->>B: geometry, start_point, and end_point
    B->>B: Draw the route and markers
```

Flask sends coordinates to OpenRouteService in longitude, latitude order. It returns the marker positions in latitude, longitude order for Leaflet. [Routing response](Web/Routing.py) · [Map rendering](Web/templates/map.html)

## Data stores

| Store | Data | Code |
| --- | --- | --- |
| `Web/data/foody_data.sqlite` | Restaurant catalog used for browsing, recommendations, and destination coordinates | [Catalog loader](Web/FoodLoading.py) |
| `Web/data/smart_tourism.db` | Accounts, email verification codes, favorites, posts, comments, and reactions. Flask creates this database on startup. | [SQLite access](Web/database.py) |
| MongoDB | Saved chatbot responses for signed-in users, grouped by username | [Response storage](Web/SaveAnswer.py) |

Opening the chatbot page clears the response collections in the configured MongoDB test database. Saved responses are temporary, and opening the page can clear responses for other users of that instance. [Chatbot page handler](Web/app.py) · [Reset implementation](Web/SaveAnswer.py)
