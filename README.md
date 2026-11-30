# Crossroads Grant Calculator

### Time tracking

| Commit                          | Hours Gained | Total | Notes                                                                                                                                             |
| ------------------------------- | ------------ | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bugfix (singular) p5            | 0.1          | 13.8  | Really ready this time trust x2                                                                                                                   |
| Bugfixes p4                     | 0.5          | 13.7  | It's actually ready to ship now, trust                                                                                                            |
| Shop intergration & bugfixes p3 | 1.8          | 13.2  | A really cool feature, shop intergration, I'm also planning to ask the orgs if I can fetch the shop data to keep the list live                    |
| Bugfixes p2                     | 0.3          | 11.4  | Most bugs fixed, yay!                                                                                                                             |
| Bugfixes + QoL + Editing        | 1.8          | 11.1  | A lot more bugs to go...                                                                                                                          |
| Filling in hours                | 1.1          | 9.3   | It's actually almost done!!                                                                                                                       |
| create, assign, reset           | 2            | 8.2   | This whole calendar is coming together really well!                                                                                               |
| render calendar                 | 1.1          | 6.2   | Pretty proud of my calendar!                                                                                                                      |
| Calendar + refactor             | 5.1          | 5.1   | I initially didn't have this chart, but decided I should implement it because the tracker is growing in scope a lot more than I initially thought |

### Links

[GitHub Page](https://git-huber123.github.io/crossroads-grant-calculator/index.html)

### Description

A calculator that lets you do lots of cool things - you can set custom day types, such as "weekend", and assign them custom hour amounts, such as giving weekends 3 hours, and then have the calculator calculate how many hours you'll need on unspecified days to get the goal. You can also set multiple deadlines besides the end-of-event date. It also lets you log hours so the planner is up-to-date on how many hours you have, see your past progress in a graph, edit your day types, and has a shop section where you can pick your goal based on an item that comes directly from the shop, instead of having to switch tabs and manually calculate the hour count.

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
