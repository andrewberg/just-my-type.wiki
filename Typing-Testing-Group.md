Group of Andrew Berg and Andre De Greef

Goals: 
- Design a Typing Test Class
- Make it general enough to be reused for multiple different implementations of game modes
- Implement it into the basic Typing Test Class
- Test and research how to include database of random words

# Meetings
## (10/5) Met in Dirac, put together a plan for TypingTest Class and researched how to implement a prototype of the TypingTest class into the Typing Test Module. 
## (10/12) Met in Dirac to put together the previously planned class and then successfully implemented a prototype into JustMyType Typing Test screen.  Pair programmed this and then tested thoroughly.
## (10/19) Met in Dirac, went over some slight bugs such as bug that was causing an empty space in the view to appear. 
## (11/3) NextWord Update 
* Added NextWord Functionality
* Changed the way labels are displayed in the TypingTestView
* Added member next_word
* Added getNextWord()
* Added makeNextWordCurWord()
* Changed getRandomWord() to edit the next_word instead of cur_word

* BUGFIXES:
* * WordList.txt had an extra line at the bottom causing the TypingTest
* to load a blank into the array

* TODO:
* Words per minute

## (11/5) WPM Update
* WPM Update * Added resetTotalWords()
* Added timer to TTViewController
* Added wpm and timer labels to TTViewController
* Refactored the block of code in TTViewController to updatelabels()
* Added resetButton to bar on top
* Added time label and wpm label init to viewDidLoad()
* Various other small things
* Added timerAction()