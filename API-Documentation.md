## PROJECTS

- `/projects` - GET all projects
- `/projects/new` - POST a new project
- `/projects/:projectId/update` - UPDATE the project based on ID
- `/projects/:projectId/delete` - DELETE the project based on ID

## SECTIONS

- `/sections` - GET all sections
- `/sections/new` - POST a new section
- `/sections/:sectionId/update` - UPDATE the section based on ID
- `/sections/:sectionId/delete` - DELETE the section based on ID

## Tasks

- `/tasks` - GET all tasks
- `/tasks/new` - POST a new task
- `/tasks/:taskId/complete` - UPDATE the task's `is_complete` value based on ID, marking it as complete or incomplete on the front end
- `/tasks/:taskId/update` - UPDATE the task's details based on ID (title, description, due date)
- `/tasks/:taskId/delete` - DELETE the task based on ID