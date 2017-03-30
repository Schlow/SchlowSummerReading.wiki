### <a name="top"># Program Setup Overview:</a>

1. Create **[Program](#programcreation)** in the admin side of SRP-Dev for testing.
   1. Create (or load template for) **[Reading Log](#readinglog)**
   1. Create **[Registration Questions](#registrationquestions)**
   1. Create **[Prizes](#prizes)** (tickets, prize drawing entries, etc.)
   1. Create **[Quests](#quests)** -- the task a patron must complete to be awarded a prize. If a **[Prizes](#prizes)** is not attached to a **[Quests](#quests)**, the **[Prizes](#prizes)** will never be awarded.
   1. **[Publish the program](#publish)** and it will appear on the SRP-dev site.
   1. Test all submissions (Reading Log, Quests, etc.) to ensure **[Prizes](#prizes)** and entries are awarded as intended.
   1. When you know the **[Program](#programcreation)** is working correctly, **[export it](#exportimport)** and make sure you keep copies of all pictures you used in it.
1. **[Import the Program](#exportimport)** on the admin side of SRP-Live.
   1. Fix **[Program](#programcreation)** name and readd pictures for the **[Program](#programcreation)** and **[Prizes](#prizes)**.
   1. Look it over to make sure all seems well.
1. **[Publish the program](#publish)** to make it appear for the public on the SRP-Live site.

Links and other testing information can be found in the [Custom SRP Program Setup Info](https://docs.google.com/a/schlowlibrary.org/document/d/1Rwe3cMihdZMYznph-9XNA92tSGdEQneG94MybYN__K8/edit?usp=sharing).

***

## <a name="programcreation">Program Creation</a>

![The first screen of the Program setup Wizard](https://github.com/Schlow/SchlowSummerReading/blob/master/programcreation1.jpg)
![The second screen of the Program setup Wizard](https://github.com/Schlow/SchlowSummerReading/blob/master/programcreation2.jpg)
![The final screen of the Program setup Wizard](https://github.com/Schlow/SchlowSummerReading/blob/master/programcreation3.jpg)

**When setting the maximum age, remember to add one year more to your advertised maximum age. Someone who is 12 and turning 13 in June is considered 13 for the whole year (age = current year - birth year). So, if your advertised age range is 0-12, you'll want to set it to be 0-13.**

[Return to top](#top)
***

## <a name="readinglog">Reading Log</a>

![The reading log setup screen](https://github.com/Schlow/SchlowSummerReading/blob/master/readinglog1.jpg)

**If you plan to reuse your reading log in the future, click on Create New Template at the bottom. Then, after you create your Reading log, you can load it into your program from the Template.

Types of Reading Logs:
* Regular Reading Log:
  * Patrons can submit reading logs for the same day multiple times.
    * Ideal when you want to know titles, authors, and other information about what patrons are reading.
  * You can use the Date field as the date read.
  * **You cannot use the "Consecutive Days Read" Quest function with this log.**
* Daily Reading Log:
  * Patrons can click on a day and fill in the fields ONCE for every day of the program.
    * Logs cannot be submitted for days in the future -- only the current day and past days.
    * **This is not a good log to use when you want information about what patrons are reading**, this is better for questions like "Did you read 20 minutes today?".
  * You can use the Consecutive Days read Quest function with this log.

![The reading log field setup screen](https://github.com/Schlow/SchlowSummerReading/blob/master/readinglog2.jpg)
Field Types: 
After you select the type, you can select the fields to add to the log (what questions/boxes you want them to fill in). Each field can be required or not required.
* Short Answer (Titles, authors, etc.)
* Long Answer (Book reviews, plot summaries, favorite character, etc.)
* Date (Puts in a small calendar and day for date selection. This field is useful for the Regular Reading Log).
* Number (Minutes read, Pages, etc.)
  * **You can designate a minimum or maximum value for the number field.** 
    *Ex. If you want how many minutes read in one day, you may want to set limits of min: 0 and max: 1440 (total # of minutes in a day)
  * If a patron enters something like 2.56, the .56 will be automatically discarded.
* Checkbox (The name should be the question you want answered by checking a box for yes or leaving it blank for no).
  * Ex. "Did you read 20 minutes today?" or "Are you done reading for today?"
  * If your reading log type is the Daily Reading Log, use the "Required" option for Checkbox to prevent issues where a patron submits the reading log too early and hasn't done everything for that day yet. 
    *I.E. When a patron has only read 15 minutes (and not 20) and the Checkbox is required, they will see they cannot submit the log that day until they can say they've read 20 minutes. **If it isn't required, they can leave it unchecked, submit it, and then never be able to get credit for the 20 minutes they've read.**
* Dropdown (You can enter multiple options to choose from a drop down list)
  * The name will be the question or prompt. After you add it, a "Choices" box will appear that you can use to add all the possible dropdown selections.
![Reading log field types created, and choices box for Dropdown option is visible.](hhttps://github.com/Schlow/SchlowSummerReading/blob/master/readinglog3.jpg)
  *Add options by clicking on "Add New Options" and fill in the box. After all your boxes are added, click update.

![Choices for the dropdown reading log option.](https://github.com/Schlow/SchlowSummerReading/blob/master/readinglog4.jpg)

[Return to top](#top)

***

## <a name="registrationquestions">Registration Questions</a>

[Return to top](#top)

***

## <a name="prizes">Prizes</a>

You need to create your Prizes before you create the Quests to award them.

Prize Types: 
Set up will be slightly different for a Prize Drawing entries versus a physical prize the patron will come in to claim. **Remember to click the "Visible to Users?" box at the end so it shows up for patrons.** There may be instances where you will want to hide prize drawings after they have been awarded & picked up.

* Physical Prize (Tickets, coupons, free book, etc.)

![First prize setup screen for physical prizes.](https://github.com/Schlow/SchlowSummerReading/blob/master/physicalprize1.jpg)

![Second prize setup screen for physical prizes.](https://github.com/Schlow/SchlowSummerReading/blob/master/physicalprize2.jpg)

* Prize Drawing entries
* Remember to click the "Prize displays as entry" box to make it entries instead of a physical prize.
  * If you want the patrons to select which prizes they want to be eligible to win via these entries, **do not include those in this Prize Drawing entry setup.** You'll need to create a second prize, which will be set up as a physical prize. On that second prize, you'll fill in the choices.


![First prize drawing entry setup screen.](https://github.com/Schlow/SchlowSummerReading/blob/master/prizeentries1.jpg)

![Second prize drawing entry setup screen.](https://github.com/Schlow/SchlowSummerReading/blob/master/prizeentries2.jpg)

![Third prize drawing entry setup screen.](https://github.com/Schlow/SchlowSummerReading/blob/master/prizeentries3.jpg)

[Return to top](#top)

***

## <a name="quests">Quests</a>

After your prizes are setup, you can begin to create Quests -- the rules for when the program will award the prize to the patrons.

Quest Types:
* **Quest** -- This quest can be used when you want to award prizes when someone registers for a program or based on their **Reading Log** entries.
* **Interactive Quest** -- This quest requires the patron to fill in a box once via the Quest tab. The box can allow any submission, or, if you'd like, it can require a correct answer.
* **Mini-Program Quest** -- This quest requires the patron to fill in one or more boxes multiple times via the Quest tab, and can function like a second reading log. This is useful for things like submitting book reviews, or keeping a list of titles read (especially useful when using the Daily Reading Log).

Each quest needs to have one or more criteria (a.k.a. steps) that the patron will fulfill to complete the quest and get the prize. A prize can be awarded when a single criteria is fulfilled, as well as when all the criteria in the quest have been completed. 

**Target versus Interval:** You can make the criteria look for a single "target" -- ex. 50 titles read, 20 days read, 500 minutes read. Or you can set the criteria to award a prize when they do a task a specified number of times: for every 5 books read, for every 5 days read, or every 100 minutes read. 

**Quests can repeat:** By checking a box, 

* **Quest** -- This quest should be used to award prizes when:
  * A patron registers for the program.
  * Based on reading logs entries:
    * How many entries have been done
    * How many consecutive days logs have been done (using Daily Reading Log only)
    * What information was entered into a field: 
      * You can search for a specific word or phrase in a field
        * If you are asking the patron to record a genre, it is a good idea to create a dropdown field with the possible genres as choices. This way you do not have to worry about a patron misspelling a genre and not getting credit for it.
      * Number values




* **Interactive Quest** -- This quest should be used for patrons to enter a single box of information. You can decide whether to accept any value or designate a correct answer the submission must match.
* * Ex. Enter the title of your favorite book or What fantasy book did you read?
* * By selecting the "Will there be a code or password to check?" box, the information entered will be checked against a correct answer you set up in the quest. The entry will not be accepted if it doesn't match.
* * *The entry will not be case sensitive.

* **Mini-Programs** -- This should be used when you want to record multiple boxes of information. 
* * Important note: You can only award a prize once with this quest. So, it should be used to track progress towards a specified goal (50 books read, 3500 pages read, 10 books reviewed) -- no custom goals can be made here.
* * For this quest, you can only designate one box to be tracked to award a prize.
* * This quest is ideal to create a second reading log to record all the titles a patron has read (in case you do not track those in your reading log).
* * Each box can be either a Text or Number field.
![First Mini-Programs setup screen.](https://github.com/Schlow/SchlowSummerReading/blob/master/miniprogquest1.jpg)

![Second Mini-Programs setup screen.](https://github.com/Schlow/SchlowSummerReading/blob/master/miniprogquest2.jpg)

![Third Mini-Programs setup screen.](https://github.com/Schlow/SchlowSummerReading/blob/master/miniprogquest3.jpg)

[Return to top](#top)

***

## <a name="exportimport">Export/Import Program</a>

[Return to top](#top)

***

## <a name="publish">Publish</a>

[Return to top](#top)