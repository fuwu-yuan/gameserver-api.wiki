**Shutdown Server**
----
  This route creates shutdown a game server, free the port used and delete its informations from the database.

* **URL**

  ```
  /gameserver-api/v1/room/$server-id
  ```

* **Method:**

  `DELETE`
  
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
    }
 
* **Error Response:**

  * **Code:** 404 Not Found <br />
    The ip return to host the game server is not registered.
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
      type : "DELETE",
      url: "/gameserver-api/v1/room/$server-id",
      success : function(r) {
        console.log(r);
      }
    });
  ```