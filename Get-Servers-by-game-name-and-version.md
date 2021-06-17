**Get Servers by game name & version**
----
  This route returns a list of all running game servers filtered by game name & version.

* **URL**

  ```
  /gameserver-api/v1/room/$game-name/$game-version
  ```

* **Method:**

  `GET`
  
*  **URL Params**
 
   **Required:**

  `game-name=[string]` The game name<br />
  `game-version=[string]` The game version<br />

* **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Reason:** OK <br />
    **Content:**
    ```
    {
      "statusCode": 200,
      "statusReason": "OK",
      "data": [
        {
          "server_id": "4",
          "name": "Join my Pong game!",
          "game": "Pong",
          "game_version": "1.0",
          "ip": "123.12.3.123",
          "port": 50000,
          "n_max_players": 8
        },
        {
          "server_id": "5",
          "name": "Another Pong game!",
          "game": "Pong",
          "game_version": "1.0",
          "ip": "123.12.3.123",
          "port": 50001,
          "n_max_players": 4
        }
      ]
    }
 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    If any SQL query fails.
    **Content:**
    ```
    {
      "statusCode": 500,
      "statusReason": "Internal Server Error",
      "error": "A session to the database cannot be established" / "The game server cannot be fetched"
    }
    ```

* **Sample Call:**

  ```javascript
    $.ajax({
      type : "GET",
      url: "/gameserver-api/v1/room/$game-name/$game-version",
      success : function(r) {
        console.log(r);
      }
    });
  ```