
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
