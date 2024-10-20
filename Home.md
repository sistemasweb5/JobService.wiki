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

Job table
* UserClient_ID: GUID (Foreign Key)
* UserWorker_ID: GUID (Foreign Key)
* created_at: Timestamp
* job_type: Varchar
* status: Varchar
* description: Text or Varchar
* price: Decimal or Float (depending on the precision you need)
* geolocation: Varchar (city, location)