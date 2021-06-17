**Get Server by id**
----
  This route returns a game running server by its id.

* **URL**

  ```
  /gameserver-api/v1/room/$server-id
  ```

* **Method:**

  `GET`
  
*  **URL Params**
 
   **Required:**

  `server-id=[string]` The server id<br />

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
      "data": {
        "server_id": "4",
        "name": "Join my Pong game!",
        "description": "Chill game, everyone is welcome",
        "game": "Pong",
        "game_version": "1.0",
        "ip": "123.12.3.123",
        "port": 50000,
        "n_max_players": 8
        "opened_on": "yyyy-mm-dd HH:MM:SS"
        "ready_for_shutdown": 0
      }
    }
 
* **Error Response:**

  * **Code:** 404 Not Found <br />
    The game server with id `server-id` does not exists.
    **Content:**
    ```
    {
      "statusCode": 404,
      "statusReason": "Not Found",
      "error": "No game server with given id found"
    }
    ```

  OR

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
      url: "/gameserver-api/v1/room/$server-id",
      success : function(r) {
        console.log(r);
      }
    });
  ```