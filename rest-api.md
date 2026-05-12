users:
1. create new user          POST    /users 
2. get lists of users       GET     /users?limit={limit}&offset={offset}
3. get certain user         GET     /users/{id}
4. update user info         PATCH   /users/{id}   
5. delete existing user     DELETE  /users/{id}

tasks:
1. create tast              POST /tasks
2. get lists of tasks       GET /tasks?user_id={user_id}&limit={limit}&offset={offset}
3. get certain task         GET /tasks/{id}
4. update task              PATCH /users/{id}
5. delete existing task     DELETE /users/{id}

stats:
1. get tasks statistics     GET /statistics?user_id={user_id}&from={from}&to={to}