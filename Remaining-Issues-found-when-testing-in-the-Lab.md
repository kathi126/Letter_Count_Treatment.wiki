## General
* Settings file: currency issue // why?
* **set round time to **4 min** instead of 20 sec** // last thing we'll be doing
* switch mode earnings are displayed with one decimal place BUT rounded. (e.g. you spent 17sec in the switch mode ...earns you 2.0 Tokens)  -> **remove rounding**! // really? where?
* There is no Next Button in Feedback Round 3 onwards (a and b). Put the button back there. // done. for control group in feedback 3-7, right? (probably still missing since timeout was deleted)

### Part 1
* delete "s" in the sentence "... in the following task**s** that lasts..." // done. also added "each"
* delete "correctly" // done
* Insert "**At the end of the experiment**, one Token will be converted..." // done

### Part 2 (1/3)
* write "get" instead of "use" // done. Only in first sentence of the paragraph, right?
* write "sequences" instead of "strings"  // done
* change formatting of text saying "...press "Next"..."  -> replace quotes with <em>Next</em> // done

### Final Results (Feedback Round 8)
* Change wording of second sentence in Feedback about total experiment earnings to be consistent with the first sentence (reports total number of sequences). // done. please check if I did change it to what you had in mind
* Variables for total number of sequences solved and total time spent in switch mode not correctly specified --> no number appears in the text // done. At least I guess so, see ###Thank you

### Beliefs
* write "sequences" instead of "strings" // done
* change the formatting such that questions are not bold (only "advanced technology" or "basic technology" should appear bold and italic). However, we don't want to mess with the otree css file. Instead of using otree template might need to write our own raw html file. // done. after two hours...^^

### Feedback tables in TREAT
* Last column of table: Probabilities are displayed in as ## %. Change displaying to include one decimal place, i.e. ##.# % // done

### Questionnaire
* Replace "skill" with the word "effort"! // done. Only changed the text but not the name of variable, though

### Thank You
* Insert € sign // done
* Check whether it is computed correctly! - There was an issue when we tested CONT. At PC06 it subtracted Tokens earned from switch mode from Tokens earned by solving sequences. i.e. 27 / 3 / Final payment 2.4 € (should be 3.0 €) // done. the output from the last round wasn't taken into account as I mistakenly set set_ouput before set_output8, I hope it works the way I put it now, I haven't tested it again.

### Optional
* On the switch mode page, we could remind them of what they are earning in switch mode. i.e. Write "You are now in the switch mode earning 1 Token per 10 seconds. You will also receive corresponding fractions of Tokens for each second spent in the switch mode."   instead of only writing "You are now in the switch mode." // all in favour? I don't think it's necessary, but let me know what you think?!

ADDED: 
### Part 2 Example (2/3)

what? share of group production is equal to probability of getting the advanced technology, right? so I changed that!
I guess the second column is a little redundant now, Georg, please have a look!
### FEEDBACKS

do you want the "correctly"s gone in all the footnotes? (since you wanted it deleted in the instructions of part 1)