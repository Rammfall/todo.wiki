# Tables and relations
## User
1. ID 
2. Username: string(30)
3. Email: string(40)
4. Password: string(40) 
## User_info
1. ID
2. First name
3. Last name
4. DOB
5. Avatar
6. [User_ID](#user)
## User_sessions
1. ID
2. refreshToken (varchar)
3. Last seen (date)
4. Device (varchar)
5. Location (varchar)
6. IP (varchar)
7. [User_ID](#user)
## Project
1. ID
2. Name
3. [User_ID](#user)
## Task
1. ID
2. Name
3. Description
4. Status
5. Deadline
6. [Project_ID](#project)
## Comment
1. ID
2. Content
3. [Task_ID](#task)
## Label
1. ID
2. Text
3. Description
4. Color
5. [User_ID](#user)
## Labels_to_tasks
1. ID
2. [Task_ID](#task)
3. [Label_ID](#label)
## Sessions
1. ID
2. Device
3. Last_active
4. [User_ID](#user)