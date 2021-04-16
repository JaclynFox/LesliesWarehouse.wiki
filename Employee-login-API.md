The employee login API accepts a LoginRequest object and gets the user's ID and password from the database. The API returns an Employee object. If the username and password submitted in the LoginRequest match, then it returns the Employee object that corresponds to that record in the database. If there is an error, it returns an Employee object with the request type of "Invalid username or password" and all other fields blank. Todo: Set up route and punch record retrieval for this API. When the route is completed, you will log in by sending a POST request with the LoginRequest in the body. You will get the last punch record by sending a GET request with the query params of the employee's ID and punch type. The initial type should be GET. If the last punch was punch out or punch out for lunch, employee will be punched back in. In production this should look like: 
Login button click > <br>
hide UI > <br>
send POST request > <br>
get Employee object response > <br>
if employee type is admin, load admin form, otherwise continue > <br>
send GET request > <br>
get PunchRecord object response > <br>
if PunchRecord object's type is LOGIN or LUNCHIN show corresponding message, otherwise continue > <br>
Load punch form. <br>
The load punch form will simply make another GET request to the API with the params of the employee's ID and a type of either LUNCHOUT or CLOCKOUT.