***Page Incomplete -- Still revising***


## Overview
Speedybot can keep track of two categories: absences and tardiness.

The commands are best thought of in pairs: `!absent` <> `!present` and `!late` <> `!ontime`

Commands have some combination of these parts: Start Date, End Date, Comment.

Before we look at examples, let's break those down:
* Start Date and End Date
  * Can be provided in four ways:
    * YYYY-MM-DD  (ex: 2021-12-31)
    * MMM dd yyyy (ex: Dec 31 2021)
    * MMM dd, yyyy (ex: Dec 31, 2021)
    * Magic words*
* Comment
  * Comments can be as long as you like. (ex: I will be storming the Castle!)

\* Magic words are 'today', 'tue', 'tuesday', 'thu', 'thursday', 'sun', and 'sunday'.  These will either give you today's date, or the date of the next Tuesday, Thursday, or Sunday. (N.B. This feature is still under construction... check the response carefully.)

Let's look at some examples to make better sense of how speedybot can help keep track of attendance.

### I'm going to miss raid on one day.
The ```!absent``` command is structured like this (required parts are shown in bold):\
 \
__!absent start_date__ end_date comment\
 \
So, let's say I'm going to be absent on July 4, 2021:
```!absent July 4, 2021```\
But maybe there's a reason?
```!absent July 4, 2021 Seizing Canada from those ungrateful Canadians```\
Maybe I'm going to be absent for a while?
```!absent July 4, 2021 July 31, 2021```\
Maybe there's a reason?
```!absent July 4, 2021 July 31, 2021 In Canadian Prison```\
Ok, this is all great, but I'm just missing this coming Thursday.
```!absent thu```\
Fine, I'll tell you why.
```!absent thu Buying presents for my cat```