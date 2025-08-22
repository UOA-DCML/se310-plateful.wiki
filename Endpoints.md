# Restaurants API Documentation

The Restaurants API is designed to power the restaurant discovery experience within our application. It provides developers with a set of endpoints that make it possible to list all restaurants, fetch specific ones by ID, search using free-text queries, apply advanced multi-criteria filters, and even explore all the cuisine types available in the system. The API is lightweight, flexible, and tailored to support a wide range of use cases, from displaying all nearby options to powering advanced search interfaces in the frontend.

All endpoints are exposed under the base path:

```bash
/api/restaurants
```

For development purposes, the API is configured to accept cross-origin requests from the following frontend origins:

- http://localhost:5173
- http://localhost:5174
- http://localhost:5175

This means you can safely connect your React (or other JS) frontend without running into CORS issues during local development.


## Endpoints Overview
### List All Restaurants: ```GET /api/restaurants```

This endpoint is the simplest entry point into the system. It will return a complete list of all restaurants stored in the backend database, without applying any filters or restrictions. Think of it as a “dump” of the restaurant catalogue, useful for initial data population or scenarios where you want to show everything to the user before applying filters on the client side.

Response: An array of Restaurant objects.

### Get a Single Restaurant by ID: ```GET /api/restaurants/{id}```

Sometimes you don’t want the whole catalogue, but rather details about a single restaurant. This endpoint does exactly that: given an id, it will return the restaurant object if it exists in the system. If no restaurant with that ID can be found, the server will currently throw an exception (a RuntimeException), which by default may show as a 500 error unless you configure a global exception handler to return a proper 404 response.

Response:
- 200 OK – The requested Restaurant object.
- 404 Not Found – If the restaurant doesn’t exist (depending on exception handling).



### Search Restaurants (Basic Free Text): ```GET /api/restaurants/search?query={query}```

This is the basic search mechanism built into the API. It allows you to search across a restaurant’s name, description, and cuisine using a case-insensitive, partial match. For example, searching for ramen will return all restaurants that have “ramen” in their name, mention it in the description, or have “Ramen” listed as their cuisine type.

If the query parameter is empty or missing, the endpoint simply returns all restaurants, effectively behaving like the “list all” endpoint.

Response: An array of matching Restaurant objects.



### Filter Restaurants (Advanced Search): ```GET /api/restaurants/filter```

The filter endpoint is more advanced and powerful than the basic search. It is designed to combine structured filtering (e.g. by cuisine type, price range, city) with optional free-text matching. All parameters are optional, meaning you can mix and match them as needed. For example, you might filter only by cuisine, or combine cuisine + city + “currently open” + free-text query in the same request.

Supported Query Parameters:
- query – free text matched against name/description/cuisine.
- cuisine – match restaurants with a specific cuisine type.
- priceMin and priceMax – define a price range filter.
- reservation – filter by reservation availability (true/false).
- openNow – filter for restaurants currently open (true/false).
- city – restrict to one or more city names (can repeat city multiple times).

Response: An array of restaurants that meet all the provided criteria.

This endpoint is particularly useful for powering the main “search + filter” functionality in the frontend, since it can handle most of the conditions users expect when browsing restaurants.



### List Available Cuisines: ```GET /api/restaurants/cuisines```

Beyond returning restaurants, the API also provides a way to retrieve the list of all cuisine types currently represented in the database. This list is filtered for non-blank values, deduplicated, and sorted alphabetically. The result is a clean, ready-to-use array that can populate dropdowns, filter menus, or autocomplete suggestions in the frontend.