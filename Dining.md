# General Approach

Our JS/JQuery-based scraper will look at [Tufts' official dining pages](http://menus.tufts.edu/foodpro/location.asp) to determine what's being served in the dining hall each day.

To start, we can parse just the current day's meals in both Dewick and Carmichael and display those to the user. Then we can add the remaining locations, and save day-by-day navigation for last.


# Notifications

Because this is a webapp, push notifications probably won't be possible. Instead, we can notify users when their favorite food will be served within the next 2-3 days using something like this:

- Store the user's favorite foods in a cookie
- On load, check if their favorite food is listed in the HTML of any menu within the next 1-2 days
- If it is, tell the user within the main Food bubble that their favorite food will be served "Tomorrow in Dewick for lunch"