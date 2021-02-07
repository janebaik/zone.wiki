Welcome to the zone wiki!


# Background info
* Zone is a unique weather app that is visually appealing for users. This project will have the basic functionality of telling users their weather (degree, cloud condition) based on the current time and location of the user, but a complex frontend design.

# Functionality & MVP for more details
1. `Telling users their weather (degree, cloud condition)` based on the current time and location of the user
2. `Continuous scrolling effect`. As the user scrolls, the user will be able to see the upcoming changes in weather. **I am thinking the user can see up to a weekend in advance? Is this too short?** The background will also change depending on the time 
3. `User will be able to search for different timezones`. A user can also save temporarily that timezone. 
4. `User will be able to search for different weather conditions` all over the world 

Bonus: adding sound depending on the weather

# Wire-Frame
This app will consist of a continuous scrolling of a single-page, search bars for the weather, time around different worlds, nav links to my Github, my LinkedIn, and an About modal. The time will move forward or backward depending on the user's scrolls. This will also update the weather and the time shown on the page. A user will also be able to search for different weather around the world and save different times.

https://wireframe.cc/MbrkWk

_note: did not know how to add an image of my drawing plan, so This is the inspirational website http://shareyourgood.mccarthy.com/_
***
# Architecture and Technologies
* Vanilla JS, HTML, and CSS 
* OpenWeatherMap or Metaweather or Weatherbit
1. How will gain the correct data of weather for the user 
2. How will you get the correct time for users. 
3. How will you "re-render" the page to show the correct information based on the user's input of time or/and location
4. How will you implement the world map feature
5. How will you implement continuous scrolling with the updating information feature
* File stucture
 1. Javascript for data logic concerning weather/time/location 
 2. background.js + index.html(html/css) for background effects 
 3. information.js will handle the logic for grabbing & updating information background.js 

# Timeline
1. Weather Feature 
2. Clock Feature
3. Frontend design
## Tables
### Functionality & MVP
* What the app can do ( user will be able to ...)
### Wireframes
* Images with functionality (blue-print)
### Architecture and Technologies
* File structure and external libraries used 
### Implementation Timeline
* Timeline