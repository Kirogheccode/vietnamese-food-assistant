# Vietnamese Food Assistant

Vietnamese Food Assistant is a Flask web app for travelers exploring Vietnamese food in Ho Chi Minh City. Ask where to try a dish, upload a photo if you don't know its name, and get driving directions to a restaurant.

## What you can do

- Find restaurants by dish and area, browse listings, and save favorite places to your account.
- Ask the chatbot for dish suggestions, a one-day meal plan, or background on Vietnamese food.
- Switch the interface between Vietnamese and English, convert currencies to or from VND, identify a banknote from a photo, and share dining notes in the community feed.

## My contributions

I'm **Nguyễn Lê Hoàng Khải**, the team lead for this seven-person Computational Thinking project.

| Area | My work |
| --- | --- |
| **Restaurant routing** | Implemented the Flask routing flow. Used Goong to geocode addresses, SQLite to look up saved destination coordinates, and OpenRouteService to calculate driving routes. |
| **Dish recognition from photos** | Integrated Gemini into the Flask image-recognition endpoint to return a predicted Vietnamese dish name for restaurant search. |
| **Favorites integration** | Connected the team's SQLite-backed favorites feature to signed-in accounts and added [tests for saving a restaurant](Web/testing/test_favorite.py) with and without a session. |
| **Google sign-in** | Integrated Google OAuth into the Flask account flow and added a username completion step for new OAuth users. |
| **Testing and documentation** | Added mocked tests for [routing](Web/testing/test_routing.py) and [dish recognition](Web/testing/test_food_recognition.py), wrote local setup instructions, and co-authored the course report. |

I also fine-tuned a dish classifier on the Vietnamese 30VNFoods dataset. Its accuracy was too low for our use case, and it covered 30 dishes. The team chose the Gemini API for the final app.

## How it works

The Flask app renders Jinja templates and serves JSON endpoints used by the browser. It includes a SQLite catalog with 1,944 restaurant records collected from Foody in Ho Chi Minh City. A second SQLite database stores accounts, favorites, and community posts. MongoDB stores chatbot responses for signed-in users during a session.

1. **Identify a dish.** The [recognition module](Web/FoodRecognition.py) sends the uploaded photo to Gemini 2.5 Flash. The browser adds the predicted dish name to the chatbot request.
2. **Find a restaurant.** The [chatbot](Web/Search_Clone_2.py) uses Gemini to extract details from the request and calls Geoapify to resolve a location when one is provided. It filters the SQLite catalog by dish and available location data, ranks candidates by rating and distance, and passes the candidates to Gemini to compose recommendations. In meal-plan mode, it looks up nutrition data through Spoonacular when available.
3. **Get directions.** The [routing module](Web/Routing.py) geocodes the starting address with Goong and prefers stored restaurant coordinates for the destination. OpenRouteService returns a driving route, which Leaflet displays on the map.

See the [feature guide](docs/FEATURES.md) for user flows and the [architecture guide](ARCHITECTURE.md) for request flows and data stores.

## Run locally

Use Python 3.12. From the repository root, create a virtual environment and install the dependencies.

```bash
cd Web
python -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, use `.\venv\Scripts\Activate.ps1` in place of the `source` command.

Copy [the environment template](Web/.env.example) to `Web/.env` beside [app.py](Web/app.py). Set a unique `SECRET_KEY` for Flask sessions. The app expects nonempty `GOOGLE_API_KEY`, `GEOAPIFY_API_KEY`, `SPOONACULAR_API_KEY`, and `ORS_API_KEY` at startup. Use valid keys before trying the corresponding features.

| Feature | Environment variables |
| --- | --- |
| Gemini chat, dish recognition, and banknote recognition | `GOOGLE_API_KEY` |
| Location-based restaurant recommendations | `GEOAPIFY_API_KEY` |
| Map and driving directions | `GOONG_API_KEY`, `ORS_API_KEY` |
| Nutrition lookup for meal plans | `SPOONACULAR_API_KEY` |
| Currency conversion | `CURRENCY_API_KEY` |
| Saved chatbot responses | `MONGODB_URI` pointing to a dedicated development instance. Opening the chatbot page clears collections in `test_db`. |
| Email verification | `SENDER_EMAIL`, `SENDER_PASSWORD` |
| Google sign-in | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| GitHub sign-in | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` |

Register `http://127.0.0.1:5000/login/google/callback` or `http://127.0.0.1:5000/login/github/callback` with the corresponding OAuth provider. Use the same host when opening the app.

The SQLite restaurant catalog is included. Flask creates an empty account database on first startup. Restaurant photos are optional. If you have the course photo collection, place it at `Web/static/foody_images/`.

From `Web/`, start the local development server and open [http://127.0.0.1:5000/](http://127.0.0.1:5000/).

```bash
python -X utf8 app.py
```

## Tests

Run the [test files](Web/testing/) separately from `Web/`. Several replace dependencies during import, so separate processes keep those mocks isolated. The image recognition and routing tests need nonempty `GOOGLE_API_KEY` and `ORS_API_KEY` values, respectively. Placeholders work for the mocked tests. UTF-8 mode lets the tests print Vietnamese diagnostics in redirected Windows output.

```bash
python -X utf8 testing/test_chatbot.py
python -X utf8 testing/test_currency.py
python -X utf8 testing/test_favorite.py
python -X utf8 testing/test_food_recognition.py
python -X utf8 testing/test_register.py
python -X utf8 testing/test_routing.py
```

## Known limitations

- The Foody catalog is a snapshot for Ho Chi Minh City. Prices, opening hours, and listings can be out of date.
- The chatbot and other API-backed features depend on network access and provider quotas. Nutrition data is unavailable for some dishes.
- The app requests Gemini 2.5 Flash. Google is retiring that model and plans to route API requests to Gemini 3.5 Flash-Lite starting December 1, 2026. Compatibility with the replacement is unverified. [Google's deprecation notice](https://aistudio.google.com/docs/deprecations#gemini-2.5-flash-models)
- Opening the chatbot page clears saved responses in the configured MongoDB test database. Use a dedicated development instance.
- A restaurant search with no catalog matches can fail while formatting the chatbot response.
