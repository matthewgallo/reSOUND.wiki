
### March 10, 2015
_What did I do yesterday?_
***
I finished setting up the design for my landing page and worked on getting OAuth with Spotify to work together nicely. Started my AJAX request for location lookup.
***
_What did I do today?_
***
I got my AJAX request working and I can now receive JSON data back from the API. I now need to pull out the location id from this data and put it in the upcoming performances API request.
***
_What could be challenging moving forward?_
***
I will need to figure out to pull out the location id  (it is in a hash inside of an array, inside of another array). Once I do this, the next task will be starting the each loop to show specific values for the upcoming events.
***
### March 11, 2015
_What did I do yesterday?_
***
I finished setting up my design so it is not left to do all at the end, made some minor changes. Worked on getting/formatting/pulling out specific things from within the JSON data I was receiving from the API.
***
_What am I going to do today?_
***
Today I am going to finish getting the specific things I want out of the JSON return for the upcoming events (events#index).
***
_Challenges?_
***
Accessing data that is within an array that's within another array. Displaying the return in the view.
***
### March 12, 2015
_What did I do yesterday?_
***
I was able to pull out the data from the returning JSON that I wanted in my index page for finding upcoming local events.
***
_What am I going to do today?_
***
Thing I most want to get done today is display this information out in to the view. I'm not sure how long this will take since I am displaying it via an AJAX request. Might be a little tricky.
***
_Challenges?_
***
The challenge today will be moving the each loop I had in my controller in to the view now that I am receiving the data that I want. I will need to do this for the show page as well, which may also be tough since I am receiving all of the data from an API request, not from the database.
***
### March 14, 2015
_What did I do yesterday?_
Yesterday I work on getting the incoming JSON for all of the events to show on the page (displaying JSON in the view). Fixed some minor styling issues with background pictures for these sections: locationwrap, artistsearchwrap, venuewrap.
***
_What am I going to do today?_
Research what database I should use. Mongo or mysql. Work on accessing one events data so I can have a show page (this depends on being able to access an id for a specific event aka I need to save this stuff to the db).
**This comment was retroactively added**: Working on getting mongodb implemented in my project for half a day was not a good use of time. Learning how to utilize this database in only one week would not be the right choice for me at this time. I decided to add a counter_id for each incoming event and that will be what I use to access a particular event's details.
***
_Challenges?_
***
Mongodb
### March 15, 2015
_What did you do yesterday?_
***
Yesterday I worked on adding some jquery. Now when you click on artist, venue, or location in the nav bar, it scrolls down nicely to that section of the page, instead of jumping down. I also fixed an issue where if you searched for an event, the results would display but in the middle of the page since I am doing an AJAX request, I added some jquery so that it automatically scrolls to the top of the page once that page loads. Also, I did some planning on setting up my database and think that I'm going to stick with mysql instead of mongo just because of the time constraint for this project. I also made some migrations containing event_json and event_id for my events, artists, and venues tables in my database, setting it up for the incoming data.
***
_What are you going to do today?_
***
Today I will do some research using JSON.parse so I can save incoming JSON data to my database. This is an important step so it will be my main focus. I will save the data for each event and the counter_id that I assigned to each incoming event (counter_id will be used to be able to display the show page for an event).
***
_Challenges?_
***
The main challenge in getting this done is figuring out how I am actually going to get this data saved to the database.
### March 16, 2015
_What did I do yesterday?_
I did a lot of research on how to store JSON in mysql (serialize, store). However, I converted all of the upcoming events to a string individually so I might not need to go this route. Each event will have it's own colum and the counter_id will be associated with each event.
***
_What am I going to do today?_
***
Most importantly, for today I need to save incoming data to the database and have the counter_id for each event, save along with each event. Work on show page stuff, so when I get it working I can just fill in all of the data specific to each event. _Actually, I don't need to user the counter_id as the id for the show page because when I save it to the db it is automatically going to have an id assigned to it._
***
_Challenges?_
***
Saving incoming JSON from songkick API to database after a search has been made on the home page, either for location's, artist's, or venue's upcoming events.
### March 17, 2015
_What did I do yesterday?_
***
I finally got incoming data from the api request saving to my database! woohoo!! I now can access the show pages for an event, I would like to access those via AJAX since everything else is so far, but I can work on that later today.
***
_What am I going to do today?_
***
I need to fix how the data is being saved, it duplicates if you search for the same thing twice, instead of using what has already been put in the database for that search. It is also returning every single event in the database and not the ones that you searched for. Despite these two gotchas...it's getting closer.
***
_Challenges?_
***
Getting my .where() for only displaying the event that I search for. And also not saving events for something that is already saved in the database. MVP presentation tomorrow!!!!!
### March 18, 2015
_What did I do yesterday?_
***
I can finally only display the results that are searched for, however, it is still displaying everything that matches the search as well as still querying the api for the info as well. I need it to be able to pull the data from the database if it already exists, if not, get it from the API and save those results to the database. I now have audio clips from Spotify for artist search. Since there can be multiple artists for location and venue search, I'm not 100% sure how to handle that. 
***
_What am I going to do today?_
***
Today, I'd like to figure out the issue I'm having with searching for an existing artist, and using what is already in the database instead of displaying what is in the database and querying the database.
***
_Challenges?_
***
I'm not sure how to only use what is already in the database, if it exists. I added an event_id column which contains a unique id for every event in my database so I think I can utilize this to display those events if someone searches for an event that those are contained within.
### March 19, 2015
_What did I do yesterday?_
***
I finally don't have searches duplicating in the database! If something already exists in the db, and is searched for, the search does not query the API, but takes the results that are already stored in the db. Navbar links are working with AJAX, redirecting to specific id wrap on home page.
***
_What am I going to do today?_
***
Today I need to figure out how to only display the Spotify info if the artist exists within the Spotify database of artists. Right now, if you click on an artist's event who is not in the Spotify database of artists, I receive a "undefined method `[]' for nil:NilClass” error. I was thinking if could just have a if check for this in the view where all of the Spotify info in rendered. We'll see...
***
_Challenges?_
***
Issue with artist's who aren't in Spotify's list of artist's, how to only display their event info from Songkick and not the Spotify stuff. Navbar links don't match up when clicking on them from a show page.
### March 23, 2015
_What did I do yesterday?_
***
Yesterday I worked on bringing in more info for the show pages of each event. I added a video for each artist, however, since it was randomly selected I couldn't control what was going to be displayed. For some artists, the videos were not appropriate. So I decided to add in biographies instead of the video.
***
_What am I going to do today?_
***
Today I need to fix an issue where if an artist does not have any biography or related artists listed. Right now, the app just breaks and I get undefined [] for nil:NilClass. This will be my main focus for today in addition to upgrading my ClearDB on heroku. I am going to need more space than 5mb to store all of the upcoming performances data.
***
_Challenges?_
***
I am not sure how I am going to show bio/related artists only if they exist. (Maybe use -> .try(:[], 'blah')???)
### March 24, 2015
_What did I do yesterday?_
***
Yesterday I was able to add some logic making artist's bios not showing up if they are nil. This was the biggest problem I was currently dealing with. I also updated my heroku db as well so I have enough space to store all of the JSON that each event is stored with. I setup up a custom url with google domains as well.
***
_What am I going to do today?_
***
Today I am going to change the date and time formatting of my events so they are more readable. I'll have to use Time.parse() and Date.parse() parse the JSON since I'm receiving it as a string and then use .strftime to display the way I want. I also want to be able to type in resoundlivemusic.com and have that redirect to the domain I setup for my application (www.resoundlivemusic.com).
***
_Challenges?_
***
I'm not sure how to redirect my domain without the www. prefix, but with some google searching I should be able to figure this out.
### March 26, 2015
_What did I do yesterday?_
***
I worked on my presentation, need to not be boring! I made a new video of my app which includes audio this time for the sample clips. Also, made sure that my deployed version of the app of functioning properly (specifically the version with the custom url, www.resoundlivemusic.com)
***
_What am I going to do today?_
***
Today, I'd like to practice my presentation a little bit more. We have more practice presentations this afternoon so this should help smooth things out.
***
_Challenges?_
***
Staying relaxed while giving my presentation. No umms, uhs. Speak louder and more clearly. Louder voice == More confident