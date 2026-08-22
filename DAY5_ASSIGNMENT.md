# DAY 5 ASSIGNMENT

**Name:** Abdiwali Abdi

---

# Exercise A: User Manual Procedure

## Creating and Activating a Python Virtual Environment and Installing a Package

### Prerequisites

Before you start, please make sure you have these things:

* A Windows computer.
* Python 3 installed.
* PowerShell installed and available on the computer.
* An internet connection.
* Basic knowledge of opening folders and using the command line.

### Procedure

**Step 1: Open PowerShell.**

**Expected result:** A PowerShell window opens and displays a command prompt.

**Step 2: Create a folder named `python_demo`.**

**Command:**

```powershell
mkdir python_demo
```

**Expected result:** A new folder named `python_demo` is created in the current location.

**Step 3: Go into the `python_demo` folder.**

**Command:**

```powershell
cd python_demo
```

**Expected result:** The PowerShell prompt shows that you are now inside the `python_demo` folder.

**Step 4: Create a Python virtual environment named `venv`.**

**Command:**

```powershell
python -m venv venv
```

**Expected result:** A new folder named `venv` is created inside the `python_demo` folder.

**Step 5: Activate the virtual environment.**

**Command:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Expected result:** `(venv)` appears at the beginning of the PowerShell prompt, showing that the virtual environment is active.

**Step 6: Install the `requests` package.**

**Command:**

```powershell
pip install requests
```

**Expected result:** The `requests` package is downloaded and installed successfully in the virtual environment.

**Step 7: Display the installed Python packages.**

**Command:**

```powershell
pip list
```

**Expected result:** A list of the installed Python packages is displayed, and `requests` appears in the list.

**Step 8: Deactivate the virtual environment.**

**Command:**

```powershell
deactivate
```

**Expected result:** `(venv)` disappears from the beginning of the PowerShell prompt, showing that the virtual environment is no longer active.

### Screenshot Description

I would include a screenshot of the PowerShell window after running the `pip list` command. The screenshot should clearly show the Python project environment and the `requests` package in the list of installed packages. This screenshot would provide evidence that the package was installed successfully.

### Troubleshooting

**Error: PowerShell does not allow the activation script to run**

A common beginner error occurs when PowerShell prevents the `Activate.ps1` script from running because script execution is disabled.

**Solution:** Run the following command in PowerShell:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the virtual environment again:

```powershell
.\venv\Scripts\Activate.ps1
```

**Expected result:** `(venv)` appears at the beginning of the PowerShell prompt, showing that the virtual environment is active.

---

# Exercise B: API Reference Entry

## Create a New Task

### Endpoint

**HTTP Method:** `POST`

**Endpoint:** `/api/v1/projects/{project_id}/tasks`

### Description

This endpoint creates a new task inside a specific project in a project management application. An authenticated user sends the task information to the server, including the task title, assignee, due date, and priority. A description can also be included, but it is optional.

If the task is created successfully, the server returns the details of the newly created task.

### Request Parameters

The endpoint uses one path parameter and five parameters in the request body.

#### Path Parameter

**`project_id`**

* **Data type:** Integer
* **Required:** Yes
* **Description:** Identifies the project where the new task will be created.

#### Request Body Parameters

**`title`**

* **Data type:** String
* **Required:** Yes
* **Description:** The name or title of the task.

**`description`**

* **Data type:** String
* **Required:** No
* **Description:** Provides additional information about the task. This field can be left out if no description is needed.

**`assignee_id`**

* **Data type:** Integer
* **Required:** Yes
* **Description:** Identifies the user who will be assigned to the task.

**`due_date`**

* **Data type:** String in `YYYY-MM-DD` format
* **Required:** Yes
* **Description:** Specifies the date by which the task should be completed.

**`priority`**

* **Data type:** String
* **Required:** Yes
* **Allowed values:** `low`, `medium`, `high`
* **Description:** Specifies how important or urgent the task is.

### Request Headers

The following headers must be included when sending a request to this endpoint.

**`Authorization`**

* **Required:** Yes
* **Description:** Contains the authentication token used to verify the identity of the user.
* **Format:** `Bearer <access_token>`

**`Content-Type`**

* **Required:** Yes
* **Description:** Tells the server that the request body is formatted as JSON.
* **Value:** `application/json`

### HTTP Response Codes

The endpoint can return the following HTTP status codes:

**201 Created**

The task was created successfully. The response includes the details of the newly created task.

**400 Bad Request**

The request contains invalid or missing information, such as an invalid date format or an unsupported priority value.

**401 Unauthorized**

The request does not contain a valid authentication token, or the token is missing or expired.

**403 Forbidden**

The user is authenticated but does not have permission to create a task in the specified project.

**404 Not Found**

The specified project or assignee could not be found.

**409 Conflict**

The task could not be created because it conflicts with existing project data or another task.

**500 Internal Server Error**

An unexpected problem occurred on the server while processing the request.

### Example Request

The following example creates a high-priority task for project 25 and assigns it to user 104.

**HTTP Request:**

```http
POST /api/v1/projects/25/tasks
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request Body:**

```json
{
  "title": "Complete database design",
  "description": "Create the database tables and relationships for the project.",
  "assignee_id": 104,
  "due_date": "2026-09-05",
  "priority": "high"
}
```

**Expected result:** The server creates the task and returns a response confirming that the task was created successfully, along with the task details.

### Example Successful Response

When the task is created successfully, the API returns HTTP status `201 Created` with the details of the new task.

**Response:**

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

**Response Body:**

```json
{
  "id": 583,
  "project_id": 25,
  "title": "Complete database design",
  "description": "Create the database tables and relationships for the project.",
  "assignee_id": 104,
  "due_date": "2026-09-05",
  "priority": "high",
  "status": "open",
  "created_at": "2026-08-22T11:35:00Z"
}
```

The response confirms that the task was created successfully and provides the task's unique ID and other stored information.

### Notes

* The `project_id` in the URL must identify an existing project.
* The `assignee_id` must belong to an existing user who can be assigned tasks.
* The `due_date` must use the `YYYY-MM-DD` format.
* The `priority` value must be `low`, `medium`, or `high`.
* The `description` field is optional and may be omitted when no additional information is needed.
* A valid authentication token is required for every request.
