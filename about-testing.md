# Description and details about my testing

### Research
https://www.vadimbulavin.com/snapshot-testing-swiftui-views/

* Research states that apple documentation suggests that one of the primary ways to test your implementation is purely through using the previews that show the UI, as well as the ability to run your code using the Simulator that creates a virtual version of the application on a phone so that the developer can test the app functionality as it runs.
* Research states this is sufficient and good for prototypes and proof of concepts (which my solution is), however for the purpose of the project i will implement some level of testing to show that testing has been considered.
* Created a UI test that checks that a note can be saved and then after this tests that the note can be deleted


# Currently an error with the nav bars giving a long error msg - a problem on apples side after research
## Nav bars have been switch to the new un-deprecated version to prevent errors
https://stackoverflow.com/questions/65316497/swiftui-navigationview-navigationbartitle-layoutconstraints-issue