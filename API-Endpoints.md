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
│  │  │  ├─ staff
│  │  │  ├─ students
│  ├─ user
├─ programs

```

## Endpoint Table
For more information, check the following table.
| URI | Methods| Authentication Required | Description |
| --- |------- | ----------------------- | ----------- |
|`/api/programs`|[GET](#get-apiprograms)||Get all programs available on the server.|
|`/api/data/user`|[GET](#get-apidatauser)|✔|Get user information from the DB.|
|`/api/data/assignments`|[GET](#get-apidataassignments), [POST](#post-apidataassignments)|✔|Get all assignments. Create a new assignment.|
|`/api/data/assignments/[assignmentId]`|[GET](#get-apidataassignmentsassignmentid)|✔|Get a specific assignment.|
|`/api/data/courses`|[GET](#get-apidatacourses), [POST](#post-apidatacourses)|✔|Get all courses, Create a new course.|
|`/api/data/courses/[courseId]`|[GET](#get-apidatacoursescourseid)|✔|Get a specific course.|
|`/api/data/courses/[courseId]/students`|[GET](#get-apidatacoursescourseidstudents), [POST](#post-apidatacoursescourseidstudents), [DELETE](#delete-apidatacoursescourseidstudents)|✔|Get, create, and delete a specific course's students.|
|`/api/data/courses/[courseId]/staff`|[GET](#get-apidatacoursescourseidstaff), [POST](#post-apidatacoursescourseidstaff), [DELETE](#delete-apidatacoursescourseidstaff)|✔|Get, create, and delete a specific course's teaching staff.|

## Endpoint Details
### GET `/api/programs`
**Response**
```js
{
	programs: ["ls", "grep", "python3", ...]
}
```

### GET `/api/data/user`
**Response**
```js
{
	user: {
		email: "pernudi@ualberta.ca",
		isAdmin: true
	}
}
```

### GET `/api/data/assignments`
**Response**
```js
{
	assignments: [
		{
			id: "cl26tu3kz0121y3ofwvab2p9s",
			name: "Lab 1",
			description: "Polish Notation is a mathematical notation where...",
			dateDue: "2022-04-20T00:18:40.931Z",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		},
		{
			id: "cl2a1iq3900011y6e9u8rr604",
			name: "Lab 2",
			description: "Reverse Polish Notation is a mathematical notation where...",
			dateDue: "2022-04-20T00:18:40.931Z",
			courseId: "cl2a1iq39000a1y6e2a92twzo"
		}
	]
}
```

### POST `/api/data/assignments`
**Request**
```js
{
	name: "Lab 2",
	description: "Reverse Polish Notation is a mathematical notation where...",
	courseName: "CMPUT 229 - Fall 2023"
}
```
**Response**
```js
{
	assignments: [
		{
			id: "cl2a1iq3900011y6e9u8rr604",
			name: "Lab 2",
			description: "Reverse Polish Notation is a mathematical notation where...",
			dateDue: "2022-04-20T00:18:40.931Z",
			courseId: "cl2a1iq39000a1y6e2a92twzo"
		}
	]
}
```

### GET `/api/data/assignments/[assignmentId]`
**Response**
```js
{
	id: "cl26tu3kz0121y3ofwvab2p9s",
	name: "Lab 1",
	description: "Polish Notation is a mathematical notation where...",
	dateDue: "2022-04-20T00:18:40.931Z",
	courseId: "cl26srdnl0049y3of3gl5ihgw"
}
```

### GET `/api/data/courses`
**Response**
```js
{
	courses: [
		{
			id: "cl26srdnl0049y3of3gl5ihgw",
			name: "CMPUT 229 - Fall 2023"
		}
	]
}
```

### POST `/api/data/courses`
**Request**
```js
{
	name: "CMPUT 229 - Fall 2023"
}
```
**Response**
```js
{
	courses: [
		{
			id: "cl26srdnl0049y3of3gl5ihgw",
			name: "CMPUT 229 - Fall 2023"
		}
	]
}
```

### GET `/api/data/courses/[courseId]`
**Response**
```js
{
	id: "cl26srdnl0049y3of3gl5ihgw",
	name: "CMPUT 229 - Fall 2023",
	students: [
		{
			userEmail: "email@example.com",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		}
	],
	assignments: [
		{
			id: "cl26tu3kz0121y3ofwvab2p9s",
			name: "Lab 1",
			description: "Polish Notation is a mathematical notation where...",
			dateDue: "2022-04-20T00:18:40.931Z",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		}
	],
	teachingStaff: [
		{
			userEmail: "pernudi@ualberta.ca",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		}
	]
}
```

### GET `/api/data/courses/[courseId]/students`
**Response**
```js
{
	students: [
		{
			userEmail: "email@example.com",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		}
	]
}
```

### POST `/api/data/courses/[courseId]/students`
**Request**
```js
{
	emails: ["user1@example.com", "user2@example.com"]
}
```
**Response**
```js
{
	students: [
		{
			userEmail: "user1@example.com",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		},
		{
			userEmail: "user2@example.com",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		}
	]
}
```

### DELETE `/api/data/courses/[courseId]/students`
**Request**
```js
{
	students: ["user1@example.com", ...]
}
```

### GET `/api/data/courses/[courseId]/staff`
**Response**
```js
{
	teachingStaff: [
		{
			userEmail: "pernudi@ualberta.ca",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		}
	]
}
```

### POST `/api/data/courses/[courseId]/staff`
**Request**
```js
{
	emails: ["user1@example.com", "user2@example.com"]
}
```
**Response**
```js
{
	teachingStaff: [
		{
			userEmail: "user1@example.com",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		},
		{
			userEmail: "user2@example.com",
			courseId: "cl26srdnl0049y3of3gl5ihgw"
		}
	]
}
```

### DELETE `/api/data/courses/[courseId]/staff`
**Response**
```js
{
	teachingStaff: ["user1@example.com", ...]
}
```