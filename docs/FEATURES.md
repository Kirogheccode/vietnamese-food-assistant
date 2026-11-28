# Feature guide

Vietnamese Food Assistant helps visitors find dishes and restaurants in Ho Chi Minh City. The [README](../README.md#run-locally) lists the local setup and API keys. The [architecture guide](../ARCHITECTURE.md) shows how requests move between the browser, Flask, data stores, and external APIs.

## Find restaurants and use the chatbot

Browse and search the local restaurant catalog from the homepage. In the chatbot, select a mode before sending a message.

| Mode | What the app returns |
| --- | --- |
| Restaurant | Restaurant cards based on the dish and location. When it can resolve the location, the app uses it to narrow the search. |
| Food | Dish or recipe suggestions. |
| Menu | A one-day meal plan with nutrition information when available. |
| Culture | A text response about Vietnamese food and culture. |

The catalog is a snapshot of 1,944 restaurants. A restaurant request with no matching entries currently displays the generic chat error. [Chatbot implementation](../Web/Search_Clone_2.py)

## Identify a dish from a photo

1. Open the chatbot in Restaurant mode and attach a photo.
2. The browser uploads the photo to `POST /api/predict`. Flask sends the image to Gemini and returns a predicted dish name.
3. The browser includes that name in the chat request. Check the predicted dish before relying on the restaurant suggestions.

A request without an image returns HTTP 400. The recognition module returns an error if Gemini fails. [Recognition module](../Web/FoodRecognition.py) · [Mocked recognition tests](../Web/testing/test_food_recognition.py)

## Get driving directions

1. Open the map, enter a starting address and a destination, then request directions.
2. Goong converts the starting address to coordinates. The app looks up the destination in SQLite and falls back to Goong if the catalog has no coordinates.
3. OpenRouteService provides the driving route. Leaflet draws the route and marks the start and end points.

A missing address returns HTTP 400. A destination that cannot be located returns HTTP 404. [Routing module](../Web/Routing.py) · [Mocked routing tests](../Web/testing/test_routing.py)

## Save a restaurant

Sign in and select Save on a restaurant card. The app stores the restaurant in the account’s favorites list. View the list on the account page and remove a favorite when needed. A guest attempting to save a restaurant receives HTTP 401.

[Favorite routes](../Web/app.py) · [Mocked favorite tests](../Web/testing/test_favorite.py)

## Other features

- **Accounts.** Register with email verification, or sign in with Google or GitHub when configured.
- **Chat history.** Signed-in users can reopen answers saved in the current chat. Opening the chatbot page clears the stored responses in the development database.
- **Currency.** Convert between a supported currency and VND, or scan a banknote photo to identify its currency and amount.
- **Community.** Browse dining posts. Signed-in users can publish posts, react, and leave comments.
