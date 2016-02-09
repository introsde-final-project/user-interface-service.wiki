### Supported API Requests

All the response of these APIs are in `JSON` format.

`Request #1: GET /user`

Lists all the user in the database.

`Request #2: GET /user/{uId}`

Gives all the personal information plus health profile of user identified by {uid}.

`Request #3: POST /user`

Creates a new user and returns the newly created person.

`Request #4: PUT /user/{uId}`

Updates the personal information of the user identified by {uId}.

`Request #5: DELETE /user/{uId}`

Deletes the user identified by {uId}.

`Request #6: GET /user/{uId}/{measureType}`

Returns the list of values of {measureType} for user identified by {uId}.

`Request #7: GET /user/{uId}/{measureType}/{hmhId}`

Returns the value of {measureType} identified by {hmhId} for user identified by {uId}.

`Request #8: POST /user/{uId}/{measureType}`

Saves a new value for the {measureType} of user identified by {uId} and archive the old value in the history.

`Request #9: PUT /user/{uId}/{measureType}/{hmhId}`

Updates value for the {measureType} of user identified by {uId} and health measure history with id {hmhId} .