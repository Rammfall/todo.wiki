---Specs---

1. It is a todo list app, with registration, login, forgot pass. 
1.1 Registration must be 3 steps:
/register/step/1/
1. Username(unique), email(unique), confirmation
2. Password
3. First name, last name and DOB

1.2 Login:
/login/
Username or email and password

1.3 Forgot:
/forgot/
Link with token on new password

2.1 In app we see dashboard, where dest all projects
/dashboard/

2.2 We can open account and show own info
/account/

2.3 And edit this info
/account/edit/

3. Projects

3.1 We can create project if click button 'create project' and edit existed project. Be opened a form with fields: Project name
/dashboard/add/
/dashboard/edit/

3.2 We can click on project and it open and we will see tasks of the project(id project it is a hash in id and time creation)
/dashboard/{project_id}

3.3 We can add(or edit/delete) tasks to project, fields: Task name, deadline, status, labels, comments and uploads photo, description
/dashboard/{project_id}/add/
/dashboard/{project_id}/{task_id}/edit/

---Technologies---

1. Express
2. TypeScript
3. TypeORM
4. Jest
5. React, Redux