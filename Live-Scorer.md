Welcome to the wiki for K-Circle's Live Scorer.

# Using The File

* Download the .pptm file from the releases.
* You need to enable macros for this file to run. Do so by closing the file, right-clicking on it in File Explorer, opening Properties and clicking the Unblock checkbox. After opening the file and accepting everything under the taskbar, it should be working.
* Download the free font [Poppins](https://drive.google.com/file/d/15bfmpOUwcz2x74_WtFnXvjSVLjhxgKw4/view?usp=sharing) for the best visual experience. Download ZIP file, extract all, right-click all files, and install.
* You can copy the template slides and use them for your questions, or add new slides. Copy the scoreboard from Slide 2 and paste into your answer slides if you’re doing the latter.
* You can change the team names in the scoreboard. To do so, make the changes to the team names in Slide 2, and in Slideshow mode, click the SYNC TEAM NAMES button to update across the entire presentation.
* DO NOT make any changes to Slide 2 except the team names.
* When presenting the quiz, click the buttons in Slide 2 in the order Reset Scores > Sync Team Names > Validate Scoreboard (continue clicking until the alert "Scoreboard Validated" pops up) > Check Duplicates
* Works best on a Windows laptop in Powerpoint. Any problem, or feedback? Email kcqc.alerts@gmail.com

# Instructions

* For the Live Scorer to work, Slide 2 needs to stay exactly the same. Do not make any changes to it.
* You can copy the template slides and use them for your questions, or add new slides. Copy the scoreboard from Slide 2 and paste into your answer slides if you’re doing the latter. 
* DO NOT click the Validate Scoreboard button until you finish your quiz and are ready to run it. If you do that, pasting the scoreboard into any slide breaks the presentation. The buttons in Slide 2 are for the slideshow. Press them before running the quiz in the order – Reset Scores > Sync Team Names > Validate Scoreboard > Check Duplicates
* The scores are saved even if you end the slideshow. The only way to lose the scores is to hit the reset button. If you want to reset scores after every round, every question, etc. just copy the Reset button from Slide 2 and paste it wherever needed. 
* You can change the team names in the scoreboard. To do so, make the changes to the team names in Slide 2, and in Slideshow mode, click the SYNC TEAM NAMES button to update across the entire presentation.

# Troubleshooting
## I added new slides after clicking Validate
* The Live Scorer needs a group named Scoreboard on every slide, and cannot run without the same. The Validate button adds a hidden Scoreboard group to every slide that does not have it. Adding the scoreboard into a slide after clicking Validate means you have two groups, which breaks the scoreboard.
* For existing slides: The only change you need to make is that you cannot add the scoreboard to your existing slides anymore, as there would be 2 scoreboards in a slide. Open up Selection Pane (Editing > Select > Selection Pane) and instead, unhide the existing Scoreboard.
* For new slides: New slides don’t have the Scoreboard group, so you can work with them as usual.
* Essentially, make sure the number of Scoreboard groups in a slide is always 0 or 1.

## The Scores don't update after a point
* As mentioned above, there needs to be a Scoreboard group in each slide, without which the Scoreboard will not run. If the scores are not updating after a certain slide, that means there are either 0 or 2 groups on that slide.
* To fix this, navigate back to Slide 2 in the slideshow. Record the scores at that point as we will Reset them soon.
* Click on Check Duplicates. If there are multiple scoreboards in a slide, an alert will pop up with the slide number. Exit the slideshow, go to the slide and open up Selection Pane (Editing > Select > Selection Pane) and delete the extra scoreboard and make the remaining one visible.
* If there are no issues with duplicates, just click on Validate Scoreboard repeatedly until the alert "Scoreboard Validated" shows up.
* Reset the scores, and update them in Slide 2 back what they were.