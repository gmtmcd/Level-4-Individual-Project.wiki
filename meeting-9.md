# Meeting Notes 14th December

### What I have done
* Completed the voice recordings section of the app
* Was initially concerned because I had to follow a tutorial on how to do it and normally when I have to look up how to do things ill start by using instructions but by the end its completely different as I’ve had to find out how to do multiple things and then change and extend things to fit my apps functionality 
* But with voice recording it seems like there is really only one way to do it as I looked up multiple sites that showed how to do it and they all did it the exact same way with the only difference with mine being that the functionality was put into a class, it uses a lot of swiftUI’s inbuilt code that you have to interact with so there’s really not much I’m able to change
* That being said I fixed this guys code as there were problems with how they requested permission to use the microphone and if permission wasn’t granted then the app would break, so I then implemented a feature that when you tried to enter the recordings view that it checked if the necessary permissions were granted and if not then a popup would come up stating that you needed to change you app settings and then would take you back to home, otherwise it lets you go and make recordings - I spent a long time on this it was really difficult to figure out how to deal with the permission and where to put the alerts to the user. Not a lot of help online about how to do this either and the apple docs weren’t that helpful for it
* I also changed the tutorial code as mine allows the user to name the file, the user before creating a recording can enter into the text field a name and this will be placed at front of the filename followed by the date and time of the recording so that all the recordings have unique names. If the user doesn’t enter a filename then it will just use date and time for the name so there’s no errors with that - This also took a really look time due to the nature of swiftUI and how files interact with each other. I couldn’t do any requests to name inside the functionality of recordings as it was all to do with file paths and so there was only a very specific place that I could access and change the name of the file path. If I put it anywhere else then it would have ended up asking for the user to name every file every time they opened up the app - eventually got it where it would check if there was a value in the text field
* So someone is able to record, delete and playback audios
* Stopped the user from being able to save a written note with no title and therefore any empty notes. It gives the user a popup saying to fill in at least the note title
* Changed the skill card colour scheme again, made it so that they all matched the colour scheme of the logo using a Coolers website
* Fixed a bug where on adding a note, the user was able to click either the question or the ‘?’ Logo to get the details popup, it meant that it was very hard to scroll down on the page as everywhere you clicked made a popup come up. Now works so that only the ‘?’ Gives the popup
* Created the statistics page
* Took some time as I didn’t use anything online for it, just used the knowledge gained of swift which was nice
* Stats are - avg words per entry for each skill, avg emotion, number of entries and then the same for over all the skills bar emotion as that stat doesn’t make sense to put over all skills
* Made the views all a bit more attractive with emojis and a slider gradient
* Did some user evals
* Implemented search and filter

### Questions
* Should i do tests?
    - Not really a major concern, maybe try and get some of the basics done but really dont spend time on it

# Next meeting: 18th January 12pm
