**Create Server**
----
  This route creates a socket server, save its informations to database and return those as json.

* **URL**

  ```
  /gameserver-api/v1/room
  ```

* **Method:**

  `POST`
  
*  **URL Params**
 
   None

* **Data Params**

   **Required:**
 
  `name=[string]` The server name<br />
  `game=[string]` The game name<br />
  `game_version=[string]` The game version<br />
  `n_max_players=[positive integer]` The max number of players<br />

   **Optional:**

  `description=[string]` Description of the server (default empty)<br />

* **Success Response:**

  * **Code:** 201 <br />
    **Reason:** Created <br />
    **Content:**
    ```
    {
      "statusCode": 201,
      "statusReason": "Created",
      "data": {
        "server_id": "4",
        "name": "Join my Pong game!",
        "description": "Chill game, everyone is welcome",
        "game": "Pong",
        "game_version": "1.0",
        "ip": "123.12.3.123",
        "port": 50000,
        "n_max_players": 8
      }
    }
    ```
    Steve's format:
    ```
    {
      id : 12,
      game : "Kobbo",
      version: "0.0.1",
      name: "My personal game",
      description: "Join my funny game!",
      open: true,
      limit: 4,
      players: []
    }
    ```
 
* **Error Response:**

  * **Code:** 409 Conflict <br />
    ### Not yet implemented!
    A server already exists with the same trouple game, version and name.
    **Content:**
    ```
    {
      status: "error",
      code: "name_already_exists",
      message: "A server with this name for the game Kobbo (0.0.1) already exists"
    }
    ```

  OR

  * **Code:** 400 Bad Request <br />
    Json is not provided / A property is missing / A mandatory property is null or blank.
    **Content:**
    ```
    {
      "statusCode": 400,
      "statusReason": "Bad Request",
      "error": "Input json is not provided" / "Input json is malformed: property `$property-name` is missing" / "Input json has (`$n`) mandatory property invalid"
    }
    ```

  OR

  * **Code:** 404 Not Found <br />
    The ip return to host the game server is not registered.
    **Content:**
    ```
    {
      "statusCode": 404,
      "statusReason": "Not Found",
      "error": "The given ip is not registered"
    }
    ```

  OR

  * **Code:** 500 Internal Server Error <br />
    If any SQL query fails or if the simple-ip-ws is not responding.
    **Content:**
    ```
    {
      "statusCode": 500,
      "statusReason": "Internal Server Error",
      "error": "A session to the database cannot be established" / "The next available server id cannot be determined" / "The public IP cannot be determined (check status of simple-ip-service)" / "An available port cannot be determined" / "The game server cannot be created"
    }
    ```

  OR

  * **Code:** 503 Service Unavailable <br />
    No available port left for the given IP. This should not happen if enough port is configured in database.
    **Content:**
    ```
    {
      "statusCode": 503,
      "statusReason": "Service Unavailable",
      "error": "No available port left corresponding to the given IP"
    }
    ```

* **Sample Call:**

  ```javascript
    $.ajax({
      type : "POST",
      url: "/gameserver-api/v1/room",
      dataType: "json",
      data: {
        game : "Kobbo",
        game_version: "0.0.1",
        name: "My personal game",
        description: "Join my funny game!",
        n_max_players: 4
      }
      success : function(r) {
        console.log(r);
      }
    });
  ```