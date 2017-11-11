Generating a valid team schedule for a _FIRST_ LEGO League (FLL) tournament is a difficult process, requiring an intelligent balance of several parameters.  Before you begin, it helps to have the basic parameters of your tournament prepared (start time, end time, etc), but you can also use the scheduler to figure out how the event needs to be structured to work correctly.

The _FIRST_ Australia Tournament Scheduler is sophisticated and expressive - there are a lot of highly configurable options available.  In order to simplify the process, the parameters are split into several areas.  There is also a set of Advanced options, which should not be necessary for a basic tournament but provides more customisability.

_FIRST_ Australia recommends that you go through the tabs one at a time, and check all available options before generating your schedule.

# Event Tab
This tab contains the global features of the tournament. 

### Number of days
Allows you to specify a multi-day event.  Most regional FLL tournaments are single-day, in which case you do not need to touch this.  
**Note**: If you increase the number of days, a "Night" is automatically added to your list of breaks (this can be deleted manually).  If you decrease the number of days, breaks in the removed days are deleted and matches/judging in the removed days is automatically moved to earlier.

### Day Names
Opens a dialog to specify the start date of the event (Not required for most things, kept for legacy import reasons) and the display names of the days of the event.  In the event of multi-day tournaments, the days will be displayed with the given names.  For instance, if you list them as "Thu" and "Fri", teams will be told their judging is at "Thu 1:00PM".  This is not used for single-day tournaments.

### Number of teams
Self-explanatory: Put the number of teams your event will be hosting.  This number is also derived from the "Edit names/numbers" dialog box, so you don't strictly need to fill this in.

### Edit names/numbers
This button opens a dialog box in which you can enter team names, numbers and pit numbers.  The easiest way to use this dialog is to copy a list of team names (e.g. from a spreadsheet) into the names box, and click "Number sequentially".  This will automatically set the number of teams and assign each team a number.
If you add/remove teams in the "Names" box, the team numbers will adjust accordingly.  Please note that names and numbers are not directly matched, rather matched by line number (so, the 10th number in the list is matched to the 10th name).

### Min. travel (mins)
This number specifies the minimum amount of time a team must be given between sessions.  Use this to ensure teams have time to get from judging to matches and vice versa.  If the schedule is particularly tight, and is having difficulty in generating, you can lower this number to increase the probability of success.

### [ADVANCED] Advanced Team Details
Sometimes teams need specific care.  There are several controls here that you can apply to individual teams:
* **Exclude from judging**: Self-explanatory; if this box is checked, the team will not be scheduled into judged events.
* **Needs extra time**: Requires that a team gets extra time for all sessions.  Useful for teams with special needs (spectrum students, ESL, etc) that would benefit from a little extra time.  The amount of extra time is specified by the [ADVANCED] "Extra time" control.
* **Arrival Time**: Time a team arrives at the event (useful particularly if teams are travelling on the day and will arrive late).  This ensures a team will not be scheduled before their arrival time for any session.  **NOTE**: If you set this too late, the team may not have time to complete all sessions.  In this case, the schedule will just fail.
* **Departure Time**: Time a team leaves the event; ensures they are not scheduled in after this time for any session.

### [ADVANCED] Extra time (mins)
Universally specifies the amount of time (in minutes) to be allocated in the case of extra time (for individual sessions or teams). 

# Judging Tab
This tab specifies the parameters for every judging session.  Each team must attend each judging session once and only once.  In [ADVANCED] mode, you can edit judging display names, add new judging sessions, or delete judging sessions.
Each judging session has a "Copy to all" button which copies all parameters (except display name and location names) to all other judging sessions.

### Start Time
Time judging session starts.  Will be pushed back if there is an overlapping break.  In the case of a multi-day event, the day must also be specified.

### Must be done by
Time judging sessions must be finished.  If they are estimated to finish after this, the schedule will not generate.  Note: This does NOT specify the actual end time of judging - when every team has been seen, judging ends.  So, if this control is set to 5PM, judging may finish at 1PM, but it cannot finish at 6PM.

### Duration (mins)
Specifies how long each actual session is (i.e. how long the team is physically there).  FLL judging should be 10 minutes, after which the team leaves.  A team's travel time is calculated using this duration: if they have judging at 10:00 with 10 minute duration, they are assumed to start travelling at 10:10.

### Buffer/cleanup time (mins)
Specifies how long the judges need in between teams.  5 minutes is generally a good amount of time to give judges a chance to write notes and prepare for the next team.  With a duration of 10 minutes and a buffer time of 5 minutes, a judging session will happen every 15 minutes, but teams can start travelling after 10.

### # Judging panels
Specifies the number of judging panels (i.e. how many teams are in judging at any time).  Generally speaking, this should be set so that no judge sees more than 12 teams maximum.

### Edit location names
Opens a dialog to specify the display names of the judging panels.  Commonly used to specify room names to help teams find where they need to go.

### [ADVANCED] Extra time in first instance
If time allows, it can be helpful to provide judges with some extra time after the first session.  This gives them a little time to figure out how judging works and get into the rhythm.  The length of extra time is specified by the Extra Time control and is added to Duration (not buffer).

### [ADVANCED] Extra time every N instances
If time allows, judges may appreciate having extra time occasionally so they can have a breather.  With this control, the scheduler will add an extra-time session as often as specified; 4-6 is usually a good number.  The length of extra time is specified by the Extra Time control and is added to Duration (not buffer).

### [ADVANCED] Fill-in policy
This shouldn't really be changed for judging; the policy specifies what to do in the event that number of teams is not evenly divisible by number of judging panels.
* Leave blanks: Just leave odd spots empty
* Use surrogates: Fill odd spots with random teams (who have already been selected once) and mark them as "surrogates" (i.e. the session doesn't count for them)

## Practice Tab
This tab allows you to add Practice Rounds - regular match rounds which do not count in rankings.  Practice rounds are specified exactly the same as match rounds.

## Matches Tab
This tab specifies Robot Game match rounds.  The format is very similar to the judging tab.  Each team must play exactly one match per round (except in the case of surrogates).  In [ADVANCED] mode, you can edit round display names, add new rounds, or delete rounds.
Each round has a "Copy to all" button which copies all parameters (except display name) to all other rounds.

### Start Time
Time round starts.  Will be pushed back if there is an overlapping break.  In the case of a multi-day event, the day must also be specified.  **NOTE**: There is a special case for match rounds whereby the start time of a round will be automatically changed to at least the end time of the previous round so rounds do not overlap.  This means you can specify all rounds to start at the same time, and they will not overlap.  This also means that you may need to reset round start times if you generate a schedule and then change your parameters.

### Must be done by
Time round must be finished.  If they are estimated to finish after this, the schedule will not generate.  Note: This does NOT specify the actual end time of matches - when every team has been seen, matches end.  So, if this control is set to 5PM, matches may finish at 1PM, but cannot finish at 6PM.

### Duration (mins)
Specifies how long each match is (i.e. how long the team is physically there).  FLL matches are minimum should be 2.5 minutes, but with setup and refereeing, minimum 3-5 should be specified, after which the team leaves.  A team's travel time is calculated using this duration: if they have a match at 10:00 with 5 minute duration, they are assumed to start travelling at 10:05.

### Buffer/cleanup time (mins)
Specifies how long the tables need in between teams.  1-3 minutes is generally a sufficient for the field to reset.  With a duration of 4 minutes and a buffer time of 1 minute, a match will happen every 5 minutes, but teams can start travelling after 4.  **Note**: 5 minutes between matches is a tight schedule, doable but difficult.  7-10 is easier if time permits.

### # Simultaneous Teams 
Specifies how many teams play at any one time.  Behaviour might be a little odd if this is not divisible by "# tables".  For FLL, 2 teams play each match, but if you want two matches simultaneously, set this to 4, and so on.

### # Tables
Specifies how many individual tables your tournament has.  For FLL, this should be an even number.

### Edit location names
Opens a dialog to specify the display names of the tables.  All rounds are assumed to use the same tables, so when you change the table names of one round, all rounds will have the same table names.

### [ADVANCED] Extra time in first instance
If time allows, it can be helpful to provide volunteers with some extra time after the first match.  This gives them a little time to figure out how things will work and get into the rhythm.  The length of extra time is specified by the Extra Time control and is added to Duration (not buffer).

### [ADVANCED] Extra time every N instances
If time allows, volunteers may appreciate having extra time occasionally so they can have a breather or catch up with delays.  With this control, the scheduler will add an extra-time session as often as specified.  The length of extra time is specified by the Extra Time control and is added to Duration (not buffer).

### [ADVANCED] Fill-in policy
This specifies what to do in the event that number of teams is not evenly divisible by number of judging panels.  "Use surrogates" is recommended for matches, since it's good for teams to play with a partner.
* Leave blanks: Just leave odd spots empty
* Use surrogates: Fill odd spots with random teams (who have already been selected once) and mark them as "surrogates" (i.e. the session doesn't count for them)

## Breaks Tab
Allows you to add/change/delete tournament breaks, both global and specific.

### Display name
The name of the break, as reported to volunteers and teams.  This can only be edited in [ADVANCED] mode.

### Start time
Time break starts.  In multi-day tournaments, day must be specified also.  Breaks are a special case where team travel time is not considered (they can travel during breaks)

### Must be done by 
Time break ends.  In multi-day tournaments, day must be specified also.

### Break applies to...
Opens a dialog to specify to which sessions the break applies.  Use this to create judging-specific breaks or match-specific breaks.  
If this dialog is not touched, and/or no sessions are selected, the break is global.  Global breaks are reported on display schedules, while specific breaks only change schedule times.

### Edit location names
Used as with judging and match rounds, except breaks only ever have one location.  To be used in the event where teams need to know where the break is (for instance, if lunch is provided in a particular building or room)

## Logos Tab
Used to specify logos printed onto schedule PDFs.  In default view, the four logos are specified in location order:  The top left logo will be placed in the top left of the PDF, and so on.
Logos uploaded will be automatically scaled to fit in the PDF (approximately square logos work best, if they have a significant aspect ratio they may scale to be too small).
**NOTE**: Currently only JPGs and PNGs are supported.  GIF, AI, EPS (etc) logos will need to be converted to one of these two formats.