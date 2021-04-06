# Meeting notes
### What I have done
* Made all the changes to the diss from feedback
* Finished the presentation, I included 3 mini videos that play on the side of a slide of some of the app interaction - initially these videos when exported as a video would be flickery but this was due to them being an .mov file while the final video was .mp4
* Created the short evaluation summary
* Filled in all the readme’s including the ones in the source code file and the manual
* Fixed issues with the UI test, I forgot that since I had changed the way the navigation bars run that this would mean the UI tests wouldn’t work anymore. These were then updated. I also changed them so that instead of a test that makes and note and a test that deletes it, I would have it there’s a test to make a note, and a test for deleting notes that creates a note and then deletes it - this meant that the two tests would not depend on each other and would be safer. SwiftUI online says that testing isn’t very good and runs its tests alphabetically or can run out of order so the new way of doing the tests is safer. The test to make a note still leave behind an actual test note that need to be manually deleted after the tests. I have looked into how to fix this but I haven’t come up with anything so far - most explanations online show someone creating a test that makes something and then nothing about deleting it as swift tests by running the actual simulator so this just seems to be how it goes. Tried using a launchArgument option but it made no difference. Is this okay?

### Questions
* Someone mentioned to me I must have a link to my GitHub somewhere, where should I put this? I currently have it in my appendix in the first section, is that fine? - yes
* I have a lot of signed consent forms from all the participants in my studies, do I just keep them safely, or do they go somewhere in submission, they have the names of the people so they can’t go anywhere really as that betrays confidentiality? - yes
* I did not include the analysis of existing products within the presentation, is this fine? - yes
* With some references such as the Moscow consortium one, there is no author given and it is just the company name. In these cases I just give the author surname as the whole business name so that it appears Agile Business Consortium 2020, is this fine? - yes
* In the design section, technologies used, I said Interface Lifecycle as this is the term used when you chose the language on Xcode, it says choose interface lifecycle, however I have changed it to development as suggested, as I wouldn’t want that to appear odd to the other marker too
* In the evaluation section I go over how my project meets the functional reqs as evidenced by the monitored evaluation tasks. Is this enough to say or should I add a section in the appendix detailing how the reqs are met? - yes probably should
* When should I put the date of the diss: when I started/finished/submission? - date finished it, that I submit it
* When is the submission portal going up? - not sure, maybe email graham 

### What I still have to do before submitting:
* Write my abstract - tell the results, give summary of everything, the problem, how I solved, what the results were
* Do a final proof-read
* Add the requirement to appendix 
* Sort out the files that are to be submitted
* Maintainability link add to the wiki