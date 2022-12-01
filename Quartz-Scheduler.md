#### [Quartz Scheduler]() ![](http://www.quartz-scheduler.org/images/logo-quartz-scheduler.png) <sup>Tutorials [2.4.0-SNAPSHOT](http://www.quartz-scheduler.org/documentation/2.4.0-SNAPSHOT/tutorials/index.html)</sup>

#### [Interface Scheduler](https://www.quartz-scheduler.org/api/2.1.7/org/quartz/Scheduler.html)

<i>This is the main interface of a Quartz Scheduler.</i>

_A Scheduler maintains a registry of [JobDetail](https://www.quartz-scheduler.org/api/2.1.7/org/quartz/JobDetail.html)s and [Trigger](https://www.quartz-scheduler.org/api/2.1.7/org/quartz/Trigger.html)s. Once registered, the Scheduler is responsible for executing Job s when their associated Trigger s fire (when their scheduled time arrives)._

_Scheduler instances are produced by a [SchedulerFactory](https://www.quartz-scheduler.org/api/2.1.7/org/quartz/SchedulerFactory.html). A scheduler that has already been created/initialized can be found and used through the same factory that produced it. **After a Scheduler has been created, it is in `"stand-by"` mode, and must have its start() method called before it will fire any Jobs**._

_Job s are to be created by the 'client program', by defining a class that implements the [Job](https://www.quartz-scheduler.org/api/2.1.7/org/quartz/Job.html) interface. [JobDetail](https://www.quartz-scheduler.org/api/2.1.7/org/quartz/JobDetail.html) objects are then created (also by the client) to define a individual instances of the Job. JobDetail instances can then be registered with the Scheduler via the scheduleJob(JobDetail, Trigger) or addJob(JobDetail, boolean) method._

_Trigger s can then be defined to fire individual Job instances based on given schedules. SimpleTrigger s are most useful for one-time firings, or firing at an exact moment in time, with N repeats with a given delay between them. CronTrigger s allow scheduling based on time of day, day of week, day of month, and month of year._

_Job s and Trigger s have a name and group associated with them, which should uniquely identify them within a single [Scheduler](https://www.quartz-scheduler.org/api/2.1.7/org/quartz/Scheduler.html). The 'group' feature may be useful for creating logical groupings or categorizations of Jobs s and Triggerss. If you don't have need for assigning a group to a given Jobs of Triggers, then you can use the DEFAULT_GROUP constant defined on this interface._

Stored Job s can also be 'manually' triggered through the use of the `triggerJob(String jobName, String jobGroup)` function.


----

 1. [SimpleTrigger](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/tutorial-lesson-05.html)

SimpleTrigger should meet your scheduling needs if you need to have a job execute exactly once at a specific moment in time, or at a specific moment in time followed by repeats at a specific interval. For example, if you want the trigger to fire at exactly 11:23:54 AM on January 13, 2015, or if you want it to fire at that time, and then fire five more times, every ten seconds.

**JobName**: 
JobName must be unique for every scheduled thread.
 * if not exception: `org.quartz.ObjectAlreadyExistsException`: Unable to store Job : 'DEFAULT.JobImplName', because one already exists with this identification.
 * As using multiple names we can trigger the same JobClazz with different JobDataMap at different Triggering time frames.

-----

#### [JobDataMap](http://www.quartz-scheduler.org/documentation/2.4.0-SNAPSHOT/tutorials/tutorial-lesson-03.html#TutorialLesson3-JobDataMap)

The JobDataMap can be used to hold any amount of (serializable) data objects which you wish to have made available to the job instance when it executes.


-----

#### [Job Stores](http://www.quartz-scheduler.org/documentation/2.4.0-SNAPSHOT/tutorials/tutorial-lesson-09.html)

JobStore’s are responsible for keeping track of all the “work data” that you give to the scheduler: jobs, triggers, calendars, etc. Selecting the appropriate JobStore for your Quartz scheduler instance is an important step. 
 
 * [RAMJobStore](http://www.quartz-scheduler.org/documentation/2.4.0-SNAPSHOT/tutorials/tutorial-lesson-09.html#TutorialLesson9-RAMJobStore)
RAMJobStore is the simplest JobStore to use, it is also the most performant (in terms of CPU time). RAMJobStore gets its name in the obvious way: **it keeps all of its data in RAM**. This is why it’s lightning-fast, and also why it’s so simple to configure. **The drawback is that when your application ends (or crashes) all of the scheduling information is lost** - this means RAMJobStore cannot honor the setting of “non-volatility” on jobs and triggers. For some applications this is acceptable - or even the desired behavior, but for other applications, this may be disastrous.

    To use RAMJobStore (and assuming you’re using StdSchedulerFactory) simply specify the class name org.quartz.simpl.RAMJobStore as the JobStore class property that you use to configure quartz:

    Configuring Quartz to use RAMJobStore `org.quartz.jobStore.class = org.quartz.simpl.RAMJobStore`

    There are no other settings you need to worry about.

-----

#### [Cron Trigger](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html)

Cron expression generator by [Cronhub](https://crontab.cronhub.io/), [FreeFormatter](https://www.freeformatter.com/cron-expression-generator-quartz.html)

Cron-Expressions are used to configure instances of CronTrigger. Cron-Expressions are strings that are actually made up of seven sub-expressions, that describe individual details of the schedule. These sub-expression are separated with white-space, and represent:

 1. Seconds
 2. Minutes
 3. Hours
 4. Day-of-Month
 5. Month
 6. Day-of-Week
 7. Year (optional field)

Spring Cron expression must consist of 6 fields: if provided more than 6 fields then it leads to error:
```
java.lang.IllegalArgumentException: Cron expression must consist of 6 fields (found 5 in "*/10 * * * *")
java.lang.IllegalArgumentException: Cron expression must consist of 6 fields (found 7 in "0 * * 1/1 * ? *")
```

A cron expression is a string comprised of 6 or 7 fields separated by white space. Fields can contain any of the allowed values, along with various combinations of the allowed special characters for that field. The fields are as follows:

Field Name | Mandatory | Allowed Values | Allowed Special Characters
-- | -- | -- | --
Seconds | YES | 0-59 | , - * /
Minutes | YES | 0-59 | , - * /
Hours | YES | 0-23 | , - * /
Day of month | YES | 1-31 | , - * ? / L W
Month | YES | 1-12 or JAN-DEC | , - * /
Day of week | YES | 1-7 or SUN-SAT | , - * ? / L #
Year | NO | empty, 1970-2099 | , - * /

So cron expressions can be as simple as this:<span> </span><tt style="box-sizing: border-box;">* * * * ? *</tt>
or more complex, like this:<span> </span><tt style="box-sizing: border-box;">0/5 14,18,3-39,52 * ? JAN,MAR,SEP MON-FRI 2002-2010</tt>


> [org.springframework.scheduling.support](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/support/package-summary.html) CronExpression

Parse the given [crontab expression](https://www.manpagez.com/man/5/crontab/) string into a CronExpression. The string has six single space-separated time and date fields:
```
 ┌───────────── second (0-59)
 │ ┌───────────── minute (0 - 59)
 │ │ ┌───────────── hour (0 - 23)
 │ │ │ ┌───────────── day of the month (1 - 31)
 │ │ │ │ ┌───────────── month (1 - 12) (or JAN-DEC)
 │ │ │ │ │ ┌───────────── day of the week (0 - 7)
 │ │ │ │ │ │          (0 or 7 is Sunday, or MON-SUN)
 │ │ │ │ │ │
 * * * * * *
```
> `org.springframework.scheduling.support.CronSequenceGenerator`

Date sequence generator for a [Crontab pattern](https://www.manpagez.com/man/5/crontab/), allowing clients to specify a pattern that the sequence matches.
The pattern is a list of six single space-separated fields: representing second, minute, hour, day, month, weekday. Month and weekday names can be given as the first three letters of the English names.

Example patterns:

```
"0 0 * * * *" = the top of every hour of every day.
"*/10 * * * * *" = every ten seconds.
"0 0 8-10 * * *" = 8, 9 and 10 o'clock of every day.
"0 0 6,19 * * *" = 6:00 AM and 7:00 PM every day.
"0 0/30 8-10 * * *" = 8:00, 8:30, 9:00, 9:30, 10:00 and 10:30 every day.
"0 0 9-17 * * MON-FRI" = on the hour nine-to-five weekdays
"0 0 0 25 12 ?" = every Christmas Day at midnight
```

----