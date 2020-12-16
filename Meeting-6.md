# Meeting notes

### What I have done?
* Ive been doing a lot of my functional programming coursework this week so ive spent a little less time on project during the week, next week ill be probably spending time on hci coursework so it might be slow progress next week a bit too
* The issue last week I was talking about where I couldn’t view a saved note has now been fixed, managed to get the note to be passed to a new view without it creating loads of errors. This then let it work in the virtual phone simulator but not in the app previews.
* I then spent a while trying to figure out what the issue was and it turned out I was missing a single line in a couple of places that called the environment onto the view and gave it permission to access the dummy persistent data within the previews and the app then let me view a saved note both on the previews and on the virtual phone
* But as I had fixed how the persistent data was working, this brought up a different issue that hadn’t come up before as I hadn’t realised there was a problem with my persistent data
* I had it that the way that the app switched from the menu view, that has the tabs of the skills you scroll through, to the content view, that has the list of notes you’ve created, was being changed by having the state changed on the menu view to false through app storage. This was how one of the tutorials I had watched was implementing it
* However, this meant that once you had for the first time switched from menu view to content view, menu view was switched to false and there was no way to turn it back to true and therefore no way to ever return to the menu screen that has the skills
* So I considered at first just have a button that switches the menu view back to true, however, this was not possible as the true and false of the menu view was controlled by the app root page and this was not accessed anymore once the view was switched to content view
* It also could not be used as it would mean that the app would save state of what view was being seen every time the app was run, meaning that if someone closed the app on the content view, the next time they opening the app it would remember what view the user was on and open there, instead of opening on the first page which should be the menu view
* So I had to spend time researching the possible ways that you can switch view and tried implementing them with a lot of failed attempts until I finally found one that work and was a much clearer path to switching the views and one that could be extendable should I be adding anymore views to the app
* Implemented this method, it works on the previews this time but not in the full simulated app and gives me a persistent storage error which tells me its again something wrong with the way im handling persistent data and probably means that somewhere I have forgotten a coupe of lines of code that im going to have to find.
* That’s what I plan to work on today and over the weekend is getting the app to the point where everything that is implemented works as it should.
* Also added the ability to name a note and have a timestamp on the note for when it was created, the list of notes created then sorts the notes based on the timestamp

* On the side of research, I went through my tables of data on word and highlighted where each participant went through each stage of reflection
* I created my own set of stages of reflection based on the cbt stages and the stages mentioned on the research papers I read
* Decided to just use the tables in word to do this as it meant that I could just hightlight them and then when I insert the tables into my dissertation they can add a bit of colour and be eye-catching whilst reading
* Took these tables and created bar charts from them
* For the general knowledge survey – I started taking some general themes from the open ended questions but mostly ended up just highlighting notable things people were saying that I will want to just mention in the dissertation instead, in terms of processed data for that survey I will most likely use the pie charts given by google forms of the yes/no answers given by participants

SHOW APP RECORDING 


# Next meeting: Thursday 4pm
