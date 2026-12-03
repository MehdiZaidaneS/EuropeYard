# EuropeYard

EuropeYard is an interactive geography-based game where players chase Mister X across Europe using buses, boats, and planes. The objective is to find and catch Mister X before running out of travel tickets.
The game combines geography, strategy, and randomness to create an entertaining experience while helping players learn about European countries, their neighbours, and their geographical connections.


## Screenshots

**Live Demo:** Coming soon — the deployment URL is not available yet.

### Game Interface
![Game1](images/Game1.png)

### Country Selection
![Game2](images/Game 2.png)


## ✨ Features

- **Interactive European Map:** Explore European countries using an interactive map powered by Leaflet.
- **Three Transportation Methods:** Travel between countries using buses, boats, and planes.
- **Destination Selection:** View possible destinations directly on the map and select your next country.
- **Mister X AI:** Mister X automatically moves between countries using randomly selected transportation methods.
- **Location Tracking:** Mister X's location is revealed periodically, helping the player narrow down his position.
- **Limited Travel Tickets:** Manage your transportation resources carefully to catch Mister X.
- **Geography Quiz:** Answer questions about European countries and their capitals.
- **Interactive Game Messages:** Receive messages and updates during gameplay.


## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript (Vanilla JS)
- [Leaflet.js](https://leafletjs.com/) – Interactive maps
- [REST Countries API](https://restcountries.com/) – Country information and geographical coordinates

### Backend
- Python
- Flask – REST API
- MySQL – Database management

## 🏗️ Project Architecture

EuropeYard uses a frontend/backend architecture.

**Frontend**
- Displays the interactive map and game interface.
- Handles player interactions and transportation selection.
- Communicates with the backend through HTTP requests.
- Updates player and Mister X positions.
- Displays game messages and location information.

**Backend**
- Provides REST API endpoints using Flask.
- Retrieves European countries from the MySQL database.
- Determines possible destinations based on transportation methods.
- Provides player-related information.

**Database**
- Stores country information.
- Contains geographical relationships between countries.
- Stores information about neighbouring countries and shared seas.

## 🔌 API Endpoints

The Flask backend provides the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/getcountry/` | Returns one randomly selected European country. |
| GET | `/getallcountries/` | Returns all European countries. |
| GET | `/busdestinations/<location>` | Returns neighbouring countries accessible by bus. |
| GET | `/boatdestinations/<location>` | Returns countries sharing the same sea. |
| GET | `/planedestinations/<location>` | Returns all other European countries accessible by plane. |
| GET | `/money/` | Returns the player's current money balance. |

Example API request:

```http
GET http://127.0.0.1:5000/getcountry/
```

Example response:

```json
{
    "country": "Spain"
}
```

## 🗺️ Map and Geographical Data

The interactive map is implemented using Leaflet.js and an Esri World Light Gray map layer.

Country coordinates are retrieved through the REST Countries API and used to position markers on the map.

Different marker icons represent the available transportation methods and Mister X's position.

## 🚀 Future Improvements

Potential improvements for future versions include:

- Multiplayer support.
- Player profiles and statistics.
- High-score leaderboard.
- Improved geography quizzes.
- Additional European geographical information.
- More advanced Mister X movement strategies.
- Improved game balancing and difficulty levels.
- A ticket shop with additional transportation resources.

