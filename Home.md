Welcome to the gameserver-api wiki!

Lists of available routes:
* [[Create Server]]
* [[Get All Servers]]
* [[Get Game Server by id]]
* [[Get Game Server by game name and version]]
* [[Shutdown Game Server]]

To use any of those routes, you also need to send, inside the header of the request, a `auth_key=yourkey` corresponding to the one saved in the database. This means unauthorized requests are rejected.
