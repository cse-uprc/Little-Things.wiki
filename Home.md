Welcome to the Little-Things wiki!

# Database Schema:
**Table: Habits**

Habit_Id INT _PRIMARY KEY_

Habit_Name VARCHAR(20) _NOT NULL_

Habit_TimeLimit INT _NOT NULL_ // amount of time to spend on task

Habit_Freq INT _NOT NULL_  // number of repetitions per day

User_Id INT _FOREIGN KEY_


**Table: Users**

User_Id INT _PRIMARY KEY_

User_Name VARCHAR(20) _NOT NULL_

User_Phrase VARCHAR(20) _NOT NULL_ // catchphrase to get user motivated

**Table: HabitCompletion**

User_Id INT _FOREIGN KEY_

Habit_Id INT _FOREIGN KEY_

When_Last_Done TIMESTAMP
`
var client = new MongoClient("mongodb+srv://admin:<password>@conversationstarter-dcvon.gcp.mongodb.net/test?retryWrites=true&w=majority");
var database = client.GetDatabase("test");
`