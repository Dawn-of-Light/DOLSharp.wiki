A Dataquest represents a quest which can be created by inserting records directly in the "dataquest" table (compared to Scripted Quests which requires some coding).

A sample quest named "[Journey] Welcome to Albion" is now available from the db-public database for learning purpose. This quest can be achieved for characters between level 1 to 10.

# How to create a new dataquest ?

Via a SQL client, you can insert the quest data : 

![SQL-legends](https://user-images.githubusercontent.com/57635141/137598345-c58331cd-03fe-4f51-948c-f38bbe346948.png)

Below is the explanation of the various part of the quest : 

Each Quest should have a complete set of startup parameters:

Name, StartType, StartName, StartRegionID, AcceptText and Description.  These determine who offers the quest and what text is displayed to the player considering accepting the quest.  

Once a quest is started each step behaves in a set order : 
Source -> Target -> Advance to Next Step 

Step 1 is considered the first step, and for each step Source is considered who started the Step and Target is considered who ends the Step. 
For each Step the following columns must have serialized values, separated by | for each Step, including Step 1.  
If the last value for any step is empty then the string should end with a double pipe ||


![quest-1](https://user-images.githubusercontent.com/57635141/137598464-4e7ac8df-6172-4874-bd66-f04e9f1df112.png)

![quest-2](https://user-images.githubusercontent.com/57635141/137598477-f62d058a-c3d7-4ab1-892a-710c122b9eab.png)

![quest-3](https://user-images.githubusercontent.com/57635141/137598482-cb27320d-c9fd-49da-bed8-3be46e8ba61b.png)

![quest-4](https://user-images.githubusercontent.com/57635141/137598488-b3ba48d1-d449-487e-be5a-710619ea0fa8.png)

![quest-5](https://user-images.githubusercontent.com/57635141/137598492-fe2b3a80-f5d5-4a83-a334-2ffd2fe8ebdc.png)

![quest-6](https://user-images.githubusercontent.com/57635141/137598500-9284f04e-2a05-4d17-a9d1-f88ad81220ac.png)

<img width="207" alt="quest-7" src="https://user-images.githubusercontent.com/57635141/137598527-39ec51d9-31fc-42bf-acce-36f0bfcfffd8.png">

![quest-8](https://user-images.githubusercontent.com/57635141/137598515-14a65d73-1f75-4b27-aac3-9db460dfc83e.png)

![quest-9](https://user-images.githubusercontent.com/57635141/137598538-03ae0421-c020-4b22-91f4-49f5f71e3526.png)

![quest-10](https://user-images.githubusercontent.com/57635141/137598541-6a667a65-5456-4194-8f99-73425b60f7be.png)



`INSERT INTO dataquest `
`(ID, Name, StartType, StartName, StartRegionID, `
`AcceptText, Description, `
`SourceName, SourceText, `
`StepType, StepText, `
`StepItemTemplates, AdvanceText, TargetName, TargetText, `
`CollectItemTemplate, MaxCount, `
`MinLevel, MaxLevel, RewardMoney, RewardXP, `
`RewardCLXP, RewardRP, RewardBP, `
`OptionalRewardItemTemplates, FinalRewardItemTemplates, `
`FinishText, QuestDependency, AllowedClasses, ClassType, LastTimeRowUpdated)`
`VALUES`
	`(40, '[Journey] Welcome to Albion', 200, 'Sir Remson', 27, `
	`'', 'Speak with Sir Remson again to learn about the various quest icons you will encounter in your aventures.', `
	`'Sir Remson;27|Sir Remson;27', 'Hail and well met, dude. I am Sir Remson, Mayor of this fine town of Holtham. You are here because you have chosen to swear fealty to the realm of Albion. We are locked in a bloody war againtst the loathsome forces of Hibernia and the barbaric hordes of Midgard.\n\nYou have come here to Constantine\'s Sound to begin your preparation for the battles ahead. You will want to begin by learning how to identify when there are quests or tasks available to you. These quests will be paramount in your advancement through your seasons and will provide you with the equipment and experience you will need to meet your foes on the field of battle.\n\nLet us not waste any more time, there is much to learn and even more to do.\nContinue speaking with me for a very quick explanation about the various icons you will encounter as your adventure through these lands.\n\nWelcome home, brave dude.|During your travels across the realm you will encounter the opportunity to participate in Quests which you can locate by the icons which Willem here will display for you.\n\nLet us begin !\n\nNew User Journey Quest Icon\nLesson Quest Icon\nClassic Quest Icon\nPending Quest Goal Icon\nQuest Completion Icon\n\nOr are you already familiar with these icons ?\n\n If you need a refresher course, don\'t hesitate to stop by and speak to me again.', `
	`'4|5', 'Speak with Sir Remson to learn about Quest Icons.|Speak with Sir Remson again to learn about the various quest icons you will encounter in your adventures.', `
	`'', NULL, 'Sir Remson;27|Sir Remson;27', '||', `
	`'||', 1, `
	`1, 10, '0', '30', `
	`NULL, NULL, NULL, `
	`NULL, NULL, `
	`'Simple enough, is it not ?', NULL, NULL, NULL, '2000-01-01 00:00:00');`

# 