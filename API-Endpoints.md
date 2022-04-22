## Endpoint Tree
The following is the tree structure of the API endpoints.

_Note: any nodes with an asterix imply that there's also an index endpoint._
```bash
api/
├─ auth/
│  ├─ [...auth0] # don't worry about this one
├─ data/
│  ├─ assignments*/
│  │  ├─ [assignmentId]
│  ├─ courses*/
│  │  ├─ [courseId]*/
│  │  ├─ staff
│  │  ├─ students
│  ├─ user
├─ programs

```

## Endpoint Table
For more information, check the following table.
| URI | Methods| Auth Required | Description | Detail Links |
| ----------- |----------- | ----------- | ----------- | ----------- |
|`/api/programs`|GET||Get all programs available on the server||
|`/api/data/user`|GET|✔|Get user information from the DB||
|`/api/data/assignments`|GET, POST|✔|Get all assignments, Create a new assignment||
|`/api/data/assignments/[assignmentId]`|GET|✔|Get a specific assignment||
|`/api/data/courses`|GET, POST|✔|Get all courses, Create a new course||
|`/api/data/courses/[courseId]`|GET|✔|Get a specific course||
|`/api/data/courses/[courseId]/students`|GET, POST, DELETE|✔|Get, create, and delete a specific course's students||
|`/api/data/courses/[courseId]/staff`|GET, POST, DELETE|✔|Get, create, and delete a specific course's teaching staff||

## Endpoint Details
TODO