# Spec Delta

## Purpose

Cho phép người dùng tạo task mới bằng một tiêu đề qua giao diện và API, đồng thời đảm bảo tiêu đề luôn bắt buộc, được chuẩn hóa và không vượt quá 200 ký tự.

## ADDED Requirements

### Requirement: Task creation form

The system SHALL render a task creation form on the main page containing a single-line title text input and a submit button labeled "Thêm".

#### Scenario: Form is visible on load

- **WHEN** the user opens the application
- **THEN** a title input and a button labeled "Thêm" are visible

### Requirement: Title normalization

The system SHALL trim leading and trailing whitespace from the submitted title before validating its length, storing it, and returning it.

#### Scenario: Surrounding whitespace is trimmed

- **GIVEN** the title `"  Mua sữa  "`
- **WHEN** the user creates a task with that title
- **THEN** the created task has the title `"Mua sữa"`

#### Scenario: Title padded to 200 characters is accepted

- **GIVEN** a 200-character title surrounded by spaces
- **WHEN** the user creates a task with that title
- **THEN** the task is created with the trimmed 200-character title

### Requirement: Title is required

The system SHALL reject task creation when the trimmed title is empty, including when the title is missing, an empty string, or contains only whitespace.

#### Scenario: API rejects an empty title

- **WHEN** `POST /tasks` receives a request whose title is missing, `""`, or `"   "`
- **THEN** the server responds with status `400` and a JSON body containing a non-empty `error` string
- **AND** no task is created

#### Scenario: UI rejects an empty title

- **GIVEN** the title input is empty or contains only whitespace
- **WHEN** the user clicks "Thêm"
- **THEN** an error message stating the title is required is displayed
- **AND** no task is created

### Requirement: Title maximum length

The system SHALL accept a trimmed title of up to and including 200 characters and MUST reject any trimmed title longer than 200 characters.

#### Scenario: API accepts the 200-character boundary

- **WHEN** `POST /tasks` receives a title of exactly 200 characters
- **THEN** the server responds with status `201` and creates the task

#### Scenario: API rejects a 201-character title

- **WHEN** `POST /tasks` receives a title of 201 characters
- **THEN** the server responds with status `400` and a JSON body containing a non-empty `error` string
- **AND** no task is created

#### Scenario: UI rejects a title over 200 characters

- **GIVEN** the title input contains 201 characters
- **WHEN** the user clicks "Thêm"
- **THEN** an error message stating the title must not exceed 200 characters is displayed
- **AND** no task is created

### Requirement: Create task API

The system SHALL expose `POST /tasks` accepting a JSON body with a `title` string and, for a valid title, create a task with a unique identifier and respond with status `201` and a JSON representation containing `id` and the trimmed `title`.

#### Scenario: Successful task creation

- **WHEN** `POST /tasks` receives `{"title": "Học OpenSpec"}`
- **THEN** the server responds with status `201` and a JSON body containing a unique `id` and `"title": "Học OpenSpec"`

#### Scenario: Each created task gets a distinct identifier

- **WHEN** `POST /tasks` is called twice with valid titles
- **THEN** both responses have status `201` and their returned `id` values are different

### Requirement: UI submission and success feedback

The system SHALL submit the entered title to `POST /tasks` when the user clicks "Thêm", and on success it SHALL clear the title input and display the created task's title in the on-page task list.

#### Scenario: Valid title is submitted from the UI

- **GIVEN** the title input contains `"Mua sữa"`
- **WHEN** the user clicks "Thêm"
- **THEN** the client sends `POST /tasks` with JSON body `{"title": "Mua sữa"}`
- **AND** after the server responds `201`, the input is cleared and `"Mua sữa"` appears in the task list

#### Scenario: Server error is shown in the UI

- **GIVEN** the user submits a title
- **WHEN** the server responds with a `400` error
- **THEN** the client displays the returned error message
- **AND** the input value is preserved and no new task appears in the task list
