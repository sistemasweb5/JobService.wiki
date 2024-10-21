Welcome to the JobService wiki!

**Links:**

1. [Trello-Link](https://trello.com/invite/b/670ff0066e1a0091f6119a1d/ATTI15b186ac392b7d9167cbc466ef0970f5147F07F7/habibis-team)

2. [Miro-Architecture](https://miro.com/app/board/uXjVLSnKid4=/?share_link_id=715557578259)

3. [Branches and Commits name convention](https://jalafoundation-my.sharepoint.com/:w:/g/personal/alex_paca_fundacion-jala_org/EUEaoQVEOjNLnYFEZih-nbcBLr6NI8ace0XuV96EiaUJZA?e=qDLbhZ)

***

**Technologies:**
* **Backend:** Node Nest.js (TypeScript)
* **BD:** Docker - PosgresQL


***
**DB Scheme:**

Job Table
- ID_Job : GUID PK
- ID UserCLiente : GUID FK
- ID UserTrabajador : GUUID FK (no mandatory)
- created_at : TimeStamp
- Job_Type varchar: varchar (plumber, electrician and others)
- status varchar: varchar ( "not assigned", "assigned","on the way","working", "done")
- description: varchar | text (in this job i need to paint my wall 500x1000)
- price : decimal | float (250 $us)