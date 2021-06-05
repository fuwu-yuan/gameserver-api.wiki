**Create Server**
----
  Create a websocket server and return data about new created server

* **URL**

  /api/servers

* **Method:**

  `POST`
  
*  **URL Params**
 
   None

* **Data Params**

   **Required:**
 
  `game=[string]` The game name<br />
  `version=[string]` The game version<br />
  `name=[string]` The game server name<br />

   **Optional:**

  `description=[string]` Description of the server (default empty)<br />
  `limit=[integer]` Max number of connexion allowed (default 0: no limit)<br />

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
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
    Server already exists (same game, version, name)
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
    Missing parameters
    **Content:**
    ```
    {
      status: "error",
      code: "missing_parameters",
      message: "Missing parameters (game, version, name are required)"
    }
    ```

* **Sample Call:**

  ```javascript
    $.ajax({
      type : "POST",
      url: "/api/room",
      dataType: "json",
      data: {
        game : "Kobbo",
        version: "0.0.1",
        name: "My personal game",
        description: "Join my funny game!",
        limit: 4
      }
      success : function(r) {
        console.log(r);
      }
    });
  ```