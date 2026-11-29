# Crossroads Grant Calculator

### Time tracking

| Commit                          | Hours Gained | Total | Notes                                                                                                                                             |
| ------------------------------- | ------------ | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shop intergration & bugfixes p3 | 1.8          | 13.2  | A really cool feature, shop intergration, I'm also planning to ask the orgs if I can fetch the shop data to keep the list live                    |
| Bugfixes p2                     | 0.3          | 11.4  | Most bugs fixed, yay!                                                                                                                             |
| Bugfixes + QoL + Editing        | 1.8          | 11.1  | A lot more bugs to go...                                                                                                                          |
| Filling in hours                | 1.1          | 9.3   | It's actually almost done!!                                                                                                                       |
| create, assign, reset           | 2            | 8.2   | This whole calendar is coming together really well!                                                                                               |
| render calendar                 | 1.1          | 6.2   | Pretty proud of my calendar!                                                                                                                      |
| Calendar + refactor             | 5.1          | 5.1   | I initially didn't have this chart, but decided I should implement it because the tracker is growing in scope a lot more than I initially thought |

### Links

[GitHub Page](https://git-huber123.github.io/crossroads-grant-calculator/index.html)

[Itch.io Page]()

### Description

I created this calculator because I didn't want to keep on trying to figure out
how much progress I had with my goal, and because I might as well make a project
out of it, no?

## Shop page

This is a fully accurate list of everything on the official crossroads shop, with direct button intergration so you can just click the button and set that item to be your goal. Live updating is planned, but for now it's just a static list, so occasionally might be out of sync from the official page.

## Planner

You can create day types, such as "Weekend", and assign them an amount of hours, such as 3 hours for weekends. Then, you can assign that day type to actual days on the calendar, letting you plan for how many hours you'll get. Currently, I don't have a feature to let you see how many hours you'll have by the end, but I'm working on it. You can also calculate how many hours you'll have to get on the days that don't have a day type (e.g. all days except for the weekends) to achieve your goal.

## Logger

This ties directly into the planner - you log how many hours you got on each day, and it renders them in the calendar, as well as using those logs to calculate things for you.

## Graph

Lets you see the pace you've been on, with a blue pace line that shows your average pace throughout the whole timespan.

## Calculator (legacy)

### Usage

Just input how many hours you have currently, and your pace, and the calculator
will tell you how many hours you'll have by the time the event ends (default
date is Feb 21, end of the in-person event, but you can change it)

You can also have the calculator auto-calculate your pace by inputting how many hours
you had at a previous date.

### Example

Say you have 20 hours, and 2 days ago you had 15 hours. If the date is 11/26/2026, you
input 20 for the "today" box, and then in the pace section, pick "Previous Date", input
11/24/2026 and 15 hours.

Now that it has the pace, it'll use the pace whne calculating and display how many hours you'll have
by the time the event ends.

Finally, it'll convert those hours into stamps, and then convert the stamps into grants
at the rate of 115 stamps per $25 grant.

## In progress

Planning page

## AI

I used barely any AI for this project: I used AI to help a little bit with styling, to help with some
of the uses of the Date object, and a few other things.
