# Review sheet for the P2 question set

This sheet is for checking `eval/questions.yaml` by hand. It lists all 40 questions in the file's order. Each entry gives the question, the reference answer, and under each supporting date the lines from that day's note that carry the answer.

## How to use it

- Read each entry and tick its box when the question, the answer and the dates are right.
- To correct a question, an answer or a date, edit `eval/questions.yaml`. This sheet is not read by any program.
- When every entry is checked, add the top-level line `verified: "Will, <date>"` to `eval/questions.yaml`.

## What to know before reading

- **Years.** Every supporting date and every `about_years` value is in a development year: 1660, 1661, 1662, 1664, 1665, 1666, 1667 or 1669. No question needs 1663 or 1668.
- **Quotes** are cut from the note files by a script, so they are the notes' own words and spelling. Where a quote crosses a line break in the note, the break is shown as one space. Money is written as in the notes (`L1349`); the answers say "pounds".
- **Sources.** A question's supporting dates name notes of its `source`. That is `pepys` except for the two attribution questions whose answer is Wheatley's, which say `source: wheatley`.
- **Aggregation questions** each carry a note on how completeness was checked (a search of the year's entries for the word).
- **Unanswerable questions** have no supporting dates. Each carries a note on how the absence was checked.

| Type | Count |
|---|---:|
| `single_fact` | 12 |
| `time_based` | 8 |
| `aggregation` | 5 |
| `change_over_time` | 5 |
| `attribution` | 4 |
| `unanswerable` | 6 |
| Total | 40 |

## Single fact (12)

### 1. `fire-burial`

- [ ] checked
- **Type:** `single_fact`
- **Question:** During the Great Fire, what did Pepys bury in a pit in the garden, and with whom?
- **Reference answer:** His wine and his Parmesan cheese (with some other things), in a pit he dug with Sir W. Pen, who put his own wine in it too.
- **Supporting entries:**
  - **1666-09-04** (`notes/pepys/1666/09/04.md`)
    > And in the evening Sir W. Pen and I did dig another, and put our wine in it; and I my Parmazan cheese, as well as my wine and some other things.

### 2. `coronation-wait`

- [ ] checked
- **Type:** `single_fact`
- **Question:** On the day of Charles II's coronation, how long did Pepys sit in Westminster Abbey before the King came in?
- **Reference answer:** From past 4 until 11, on a great scaffold across the north end of the Abbey.
- **Supporting entries:**
  - **1661-04-23** (`notes/pepys/1661/04/23.md`)
    > did get up into a great scaffold across the North end of the Abbey, where with a great deal of patience I sat from past 4 till 11 before the King came in.

### 3. `naseby-renamed`

- [ ] checked
- **Type:** `single_fact`
- **Question:** What new name did the King and the Duke give the ship Naseby in May 1660?
- **Reference answer:** The Charles.
- **Supporting entries:**
  - **1660-05-23** (`notes/pepys/1660/05/23.md`)
    > After dinner the King and Duke altered the name of some of the ships, viz. the Nazeby into Charles; the Richard, James;

### 4. `harrison-execution`

- [ ] checked
- **Type:** `single_fact`
- **Question:** Whom did Pepys go to Charing Cross to see hanged, drawn and quartered in October 1660, and how did Pepys say the man looked?
- **Reference answer:** Major-General Harrison, who looked as cheerful as any man could do in that condition.
- **Supporting entries:**
  - **1660-10-13** (`notes/pepys/1660/10/13.md`)
    > I went out to Charing Cross, to see Major-general Harrison hanged, drawn; and quartered; which was done there, he looking as cheerful as any man could do in that condition. He was presently cut down, and his head and heart shown to the people, at which there was great shouts of joy.

### 5. `midsummer-opinion`

- [ ] checked
- **Type:** `single_fact`
- **Question:** What did Pepys think of "A Midsummer Night's Dream" when he saw it?
- **Reference answer:** That it was the most insipid, ridiculous play he ever saw in his life; he had never seen it before and never would again. His only pleasure was some good dancing and some handsome women.
- **Supporting entries:**
  - **1662-09-29** (`notes/pepys/1662/09/29.md`)
    > and then to the King’s Theatre, where we saw “Midsummer’s Night’s Dream,” which I had never seen before, nor shall ever again, for it is the most insipid ridiculous play that ever I saw in my life. I saw, I confess, some good dancing and some handsome women, which was all my pleasure.

### 6. `periwig-plague-fear`

- [ ] checked
- **Type:** `single_fact`
- **Question:** During the plague, why did Pepys think nobody would dare to buy hair for periwigs?
- **Reference answer:** For fear of infection: the hair might have been cut off the heads of people dead of the plague.
- **Supporting entries:**
  - **1665-09-03** (`notes/pepys/1665/09/03.md`)
    > a wonder what will be the fashion after the plague is done, as to periwiggs, for nobody will dare to buy any haire, for fear of the infection, that it had been cut off of the heads of people dead of the plague.

### 7. `medway-gold`

- [ ] checked
- **Type:** `single_fact`
- **Question:** When the Dutch came up the river in June 1667, what did Pepys send into the country with his father and his wife?
- **Reference answer:** About 1,300 pounds in gold, in their night-bag; they went by coach at two hours' warning.
- **Supporting entries:**
  - **1667-06-13** (`notes/pepys/1667/06/13.md`)
    > which put me into such a fear, that I presently resolved of my father’s and wife’s going into the country; and, at two hours’ warning, they did go by the coach this day, with about L1300 in gold in their night-bag.

### 8. `diary-end-reason`

- [ ] checked
- **Type:** `single_fact`
- **Question:** Why did Pepys stop keeping his diary?
- **Reference answer:** His eyes: writing was undoing them almost every time he took a pen in his hand, and he feared going blind. He resolved to have the journal kept by his people in long-hand from then on.
- **Supporting entries:**
  - **1669-05-31** (`notes/pepys/1669/05/31.md`)
    > And thus ends all that I doubt I shall ever be able to do with my own eyes in the keeping of my journal, I being not able to do it any longer, having done now so long as to undo my eyes almost every time that I take a pen in my hand; and, therefore, whatever comes of it, I must forbear: and, therefore, resolve, from this time forward, to have it kept by my people in long-hand
    > And so I betake myself to that course, which is almost as much as to see myself go into my grave: for which, and all the discomforts that will accompany my being blind, the good God prepare me!

### 9. `fire-woken`

- [ ] checked
- **Type:** `single_fact`
- **Question:** Who woke Pepys with news of the Great Fire, and at about what hour?
- **Reference answer:** Jane, one of his maids, at about three in the morning.
- **Supporting entries:**
  - **1666-09-02** (`notes/pepys/1666/09/02.md`)
    > Some of our mayds sitting up late last night to get things ready against our feast to-day, Jane called us up about three in the morning, to tell us of a great fire they saw in the City.

### 10. `plague-houses-tobacco`

- [ ] checked
- **Type:** `single_fact`
- **Question:** What did Pepys buy after he first saw houses in Drury Lane marked with a red cross?
- **Reference answer:** Some roll-tobacco, to smell and to chew, which took away his apprehension.
- **Supporting entries:**
  - **1665-06-07** (`notes/pepys/1665/06/07.md`)
    > This day, much against my will, I did in Drury Lane see two or three houses marked with a red cross upon the doors, and “Lord have mercy upon us” writ there; which was a sad sight to me, being the first of the kind that, to my remembrance, I ever saw. It put me into an ill conception of myself and my smell, so that I was forced to buy some roll-tobacco to smell to and chaw, which took away the apprehension.

### 11. `nelly-may-day`

- [ ] checked
- **Type:** `single_fact`
- **Question:** Where did Pepys see Nell Gwyn on May Day 1667, and how was she dressed?
- **Reference answer:** Standing at the door of her lodgings in Drury Lane, in her smock sleeves and bodice.
- **Supporting entries:**
  - **1667-05-01** (`notes/pepys/1667/05/01.md`)
    > and saw pretty Nelly standing at her lodgings’ door in Drury-lane in her smock sleeves and bodice, looking upon one: she seemed a mighty pretty creature.

### 12. `may-day-coach`

- [ ] checked
- **Type:** `single_fact`
- **Question:** How were the horses of Pepys's coach dressed for his May Day ride in 1669?
- **Reference answer:** Their manes and tails were tied with red ribbons.
- **Supporting entries:**
  - **1669-05-01** (`notes/pepys/1669/05/01.md`)
    > And so anon we went alone through the town with our new liveries of serge, and the horses’ manes and tails tied with red ribbons, and the standards there gilt with varnish, and all clean, and green refines, that people did mightily look upon us; and, the truth is, I did not see any coach more pretty, though more gay, than ours, all the day.

## Time based (8)

### 13. `first-tea`

- [ ] checked
- **Type:** `time_based`
- **Question:** On what date did Pepys first drink tea?
- **Reference answer:** 25 September 1660.
- **Supporting entries:**
  - **1660-09-25** (`notes/pepys/1660/09/25.md`)
    > And afterwards I did send for a cup of tee’ (a China drink) of which I never had drank before, and went away.

### 14. `first-women-on-stage`

- [ ] checked
- **Type:** `time_based`
- **Question:** On what date did Pepys first see women act on the stage, and at which play?
- **Reference answer:** 3 January 1661, at "Beggars' Bush".
- **Supporting entries:**
  - **1661-01-03** (`notes/pepys/1661/01/03.md`)
    > to the Theatre, where was acted “Beggars’ Bush,” it being very well done; and here the first time that ever I saw women come upon the stage.

### 15. `king-lands-dover`

- [ ] checked
- **Type:** `time_based`
- **Question:** On what date did Pepys go ashore at Dover as Charles II landed there?
- **Reference answer:** 25 May 1660.
- **Supporting entries:**
  - **1660-05-25** (`notes/pepys/1660/05/25.md`)
    > in a boat by ourselves, and so got on shore when the King did, who was received by General Monk with all imaginable love and respect at his entrance upon the land of Dover.

### 16. `uncle-robert-death`

- [ ] checked
- **Type:** `time_based`
- **Question:** On what date did Pepys learn that his uncle Robert had died, and when had the uncle died?
- **Reference answer:** He learned it on 6 July 1661; his uncle had died the day before, 5 July.
- **Supporting entries:**
  - **1661-07-06** (`notes/pepys/1661/07/06.md`)
    > Waked this morning with news, brought me by a messenger on purpose, that my uncle Robert is dead, and died yesterday; so I rose sorry in some respect, glad in my expectations in another respect.

### 17. `mother-death-news`

- [ ] checked
- **Type:** `time_based`
- **Question:** On what date did Pepys receive the news of his mother's death, and when had she died?
- **Reference answer:** He received it on 27 March 1667; she had died on the Monday before (25 March), about five or six o'clock in the afternoon.
- **Supporting entries:**
  - **1667-03-25** (`notes/pepys/1667/03/25.md`)
    > Thence home, and there I find letters from my brother, which tell me that yesterday when he wrote my mother did rattle in the throat so as they did expect every moment her death
  - **1667-03-27** (`notes/pepys/1667/03/27.md`)
    > So I home, and there up to my wife in our chamber, and there received from my brother the newes of my mother’s dying on Monday, about five or six o’clock in the afternoon
- **Note:** The entry says "on Monday"; 25 March is my reckoning (27 March 1667 was a Wednesday, counting from Sunday 2 September 1666). The 25 March entry is listed because it shows she was dying two days before.

### 18. `royal-charles-news`

- [ ] checked
- **Type:** `time_based`
- **Question:** On what date did Pepys record the news that the Dutch had broken the chain and burned English ships, the Royal Charles among them?
- **Reference answer:** 12 June 1667.
- **Supporting entries:**
  - **1667-06-12** (`notes/pepys/1667/06/12.md`)
    > where all our hearts do now ake; for the newes is true, that the Dutch have broke the chaine and burned our ships, and particularly “The Royal Charles,” other particulars I know not, but most sad to be sure.

### 19. `romeo-juliet-date`

- [ ] checked
- **Type:** `time_based`
- **Question:** On what date did Pepys see "Romeo and Juliet"?
- **Reference answer:** 1 March 1662.
- **Supporting entries:**
  - **1662-03-01** (`notes/pepys/1662/03/01.md`)
    > and thence to the Opera, and there saw “Romeo and Juliet,” the first time it was ever acted; but it is a play of itself the worst that ever I heard in my life, and the worst acted that ever I saw these people do

### 20. `fire-to-burial-days`

- [ ] checked
- **Type:** `time_based`
- **Question:** How many days after he was first woken with news of the Great Fire did Pepys bury his wine and cheese?
- **Reference answer:** Two days: he was woken early on 2 September 1666 and buried them on the evening of 4 September.
- **Supporting entries:**
  - **1666-09-02** (`notes/pepys/1666/09/02.md`)
    > Jane called us up about three in the morning, to tell us of a great fire they saw in the City.
  - **1666-09-04** (`notes/pepys/1666/09/04.md`)
    > And in the evening Sir W. Pen and I did dig another, and put our wine in it; and I my Parmazan cheese, as well as my wine and some other things.

## Aggregation (5)

### 21. `hamlet-1661`

- [ ] checked
- **Type:** `aggregation`
- **Question:** On which dates in 1661 did Pepys see "Hamlet"?
- **Reference answer:** Three: 24 August, 27 November and 5 December 1661.
- **Supporting entries:**
  - **1661-08-24** (`notes/pepys/1661/08/24.md`)
    > and then straight to the Opera, and there saw “Hamlet, Prince of Denmark,” done with scenes very well, but above all, Betterton did the prince’s part beyond imagination.
  - **1661-11-27** (`notes/pepys/1661/11/27.md`)
    > to the Theatre, and there saw “Hamlett” very well done
  - **1661-12-05** (`notes/pepys/1661/12/05.md`)
    > my wife and I to the Opera, and saw “Hamlett” well performed.
- **Note:** Completeness: a search of every 1661 entry for "Haml" finds these three days and no other.

### 22. `tempest-1667`

- [ ] checked
- **Type:** `aggregation`
- **Question:** On which dates in 1667 did Pepys see "The Tempest"?
- **Reference answer:** Three: 7 November, 13 November and 12 December 1667.
- **Supporting entries:**
  - **1667-11-07** (`notes/pepys/1667/11/07.md`)
    > at noon resolved with Sir W. Pen to go see “The Tempest,” an old play of Shakespeare’s, acted, I hear, the first day;
  - **1667-11-13** (`notes/pepys/1667/11/13.md`)
    > and there saw the Tempest again, which is very pleasant, and full of so good variety that I cannot be more pleased almost in a comedy, only the seamen’s part a little too tedious.
  - **1667-12-12** (`notes/pepys/1667/12/12.md`)
    > I all alone to the Duke of York’s house, and saw “The Tempest,” which, as often as I have seen it, I do like very well, and the house very full.
- **Note:** Completeness: a search of every 1667 entry for "Tempest" finds these three days and no other.

### 23. `comet-december-1664`

- [ ] checked
- **Type:** `aggregation`
- **Question:** On which days in December 1664 does Pepys mention the comet?
- **Reference answer:** Six: 15, 17, 21, 23, 24 and 27 December 1664.
- **Supporting entries:**
  - **1664-12-15** (`notes/pepys/1664/12/15.md`)
    > So to the Coffeehouse, where great talke of the Comet seen in several places; and among our men at sea, and by my Lord Sandwich
  - **1664-12-17** (`notes/pepys/1664/12/17.md`)
    > Mighty talke there is of this Comet that is seen a’nights; and the King and Queene did sit up last night to see it, and did, it seems.
  - **1664-12-21** (`notes/pepys/1664/12/21.md`)
    > My Lord Sandwich this day writes me word that he hath seen (at Portsmouth) the Comet, and says it is the most extraordinary thing that ever he saw.
  - **1664-12-23** (`notes/pepys/1664/12/23.md`)
    > I purpose to endeavour to be called in the morning to see the Comet
  - **1664-12-24** (`notes/pepys/1664/12/24.md`)
    > but no Comet to be seen.
    > This evening I being informed did look and saw the Comet, which is now, whether worn away or no I know not, but appears not with a tail, but only is larger and duller than any other star
  - **1664-12-27** (`notes/pepys/1664/12/27.md`)
    > The Comet appeared again to-night, but duskishly.
- **Note:** Completeness: a search of every 1664 entry for "comet" or "blazing" finds these six days and no other.

### 24. `beauty-retire-1666`

- [ ] checked
- **Type:** `aggregation`
- **Question:** On which dates in 1666 does Pepys mention his song "Beauty retire"?
- **Reference answer:** Five: 3 January, 23 February, 22 August, 9 November and 5 December 1666.
- **Supporting entries:**
  - **1666-01-03** (`notes/pepys/1666/01/03.md`)
    > Mrs. Coleman sang my words I set of “Beauty retire,” and I think it is a good song, and they praise it mightily.
  - **1666-02-23** (`notes/pepys/1666/02/23.md`)
    > and teaching her my song of “Beauty retire,” which she sings and makes go most rarely, and a very fine song it seems to be.
  - **1666-08-22** (`notes/pepys/1666/08/22.md`)
    > She tells me my song, of “Beauty Retire” is mightily cried up, which I am not a little proud of;
  - **1666-11-09** (`notes/pepys/1666/11/09.md`)
    > would by all means have my song of “Beauty, retire.” which Knipp had spread abroad; and he extols it above any thing he ever heard, and, without flattery, I know it is good in its kind.
  - **1666-12-05** (`notes/pepys/1666/12/05.md`)
    > After dinner I did give him my song, “Beauty retire,” which he has often desired of me, and without flattery I think is a very good song.
- **Note:** Completeness: a search of every 1666 entry for "Beauty retire" (with or without a comma) finds these five days and no other. He also mentions the song on 9 December 1665, which the question leaves out.

### 25. `year-end-worth`

- [ ] checked
- **Type:** `aggregation`
- **Question:** What did Pepys reckon himself worth at the close of each of the years 1664, 1665 and 1666?
- **Reference answer:** 1,349 pounds at the end of 1664; 4,400 pounds at the end of 1665; above 6,200 pounds at the end of 1666.
- **Supporting entries:**
  - **1664-12-31** (`notes/pepys/1664/12/31.md`)
    > to find myself, by the great blessing of God, worth L1349, by which, as I have spent very largely, so I have laid up above L500 this yeare above what I was worth this day twelvemonth.
  - **1665-12-31** (`notes/pepys/1665/12/31.md`)
    > I have raised my estate from L1300 in this year to L4400.
  - **1666-12-31** (`notes/pepys/1666/12/31.md`)
    > I do find myself worth in money, all good, above L6,200; which is above L1800 more than I was the last year.

## Change over time (5)

### 26. `macbeth-opinion`

- [ ] checked
- **Type:** `change_over_time`
- **Question:** How did Pepys's opinion of the play "Macbeth" change between 1664 and 1667?
- **Reference answer:** It rose. In November 1664 he called it a pretty good play, though admirably acted. By December 1666 it was a most excellent play for variety, in January 1667 a most excellent play in all respects, and in April 1667 one of the best plays for a stage that he ever saw.
- **Supporting entries:**
  - **1664-11-05** (`notes/pepys/1664/11/05.md`)
    > to the Duke’s house to a play, “Macbeth,” a pretty good play, but admirably acted.
  - **1666-12-28** (`notes/pepys/1666/12/28.md`)
    > and there saw “Macbeth” most excellently acted, and a most excellent play for variety.
  - **1667-01-07** (`notes/pepys/1667/01/07.md`)
    > and saw “Macbeth,” which, though I saw it lately, yet appears a most excellent play in all respects, but especially in divertisement, though it be a deep tragedy;
  - **1667-04-19** (`notes/pepys/1667/04/19.md`)
    > Here we saw “Macbeth,” which, though I have seen it often, yet is it one of the best plays for a stage, and variety of dancing and musique, that ever I saw.
- **Note:** He saw it twice more in 1667 (16 October and 6 November), when a poor actor stood in for Betterton; the answer does not need those days.

### 27. `nell-comic-serious`

- [ ] checked
- **Type:** `change_over_time`
- **Question:** How did Pepys's judgement of Nell Gwyn's acting differ between her comic part in "The Maiden Queen" in March 1667 and her serious part in "The Indian Emperor" in August 1667?
- **Reference answer:** In March he thought her comic part, Florimell, so well done that he never hoped to see the like again by man or woman. In August he was most infinitely displeased to see her act the Emperor's daughter, a great and serious part, which he said she did most basely.
- **Supporting entries:**
  - **1667-03-02** (`notes/pepys/1667/03/02.md`)
    > there is a comical part done by Nell, which is Florimell, that I never can hope ever to see the like done again, by man or woman.
  - **1667-08-22** (`notes/pepys/1667/08/22.md`)
    > where I find Nell come again, which I am glad of; but was most infinitely displeased with her being put to act the Emperour’s daughter; which is a great and serious part, which she do most basely.

### 28. `plague-weekly-1665`

- [ ] checked
- **Type:** `change_over_time`
- **Question:** How did the weekly number of plague deaths that Pepys records change between 20 July and 20 September 1665?
- **Reference answer:** It rose throughout: 1,089 in the week he notes on 20 July, 2,020 on 3 August, 6,102 on 31 August and 7,165 on 20 September, which was in the biggest Bill yet.
- **Supporting entries:**
  - **1665-07-20** (`notes/pepys/1665/07/20.md`)
    > So walked to Redriffe, where I hear the sickness is, and indeed is scattered almost every where, there dying 1089 of the plague this week.
  - **1665-08-03** (`notes/pepys/1665/08/03.md`)
    > to enquire how the plague is in the City this week by the Bill; which by chance, at Greenwich, I had heard was 2,020 of the plague, and 3,000 and odd of all diseases;
  - **1665-08-31** (`notes/pepys/1665/08/31.md`)
    > In the City died this week 7,496 and of them 6,102 of the plague.
  - **1665-09-20** (`notes/pepys/1665/09/20.md`)
    > the Duke showed us the number of the plague this week, brought in the last night from the Lord Mayor; that it is encreased about 600 more than the last, which is quite contrary to all our hopes and expectations, from the coldness of the late season. For the whole general number is 8,297, and of them the plague 7,165; which is more in the whole by above 50, than the biggest Bill yet;

### 29. `worth-1660`

- [ ] checked
- **Type:** `change_over_time`
- **Question:** How did what Pepys reckoned himself worth change over the course of 1660?
- **Reference answer:** It grew from about 40 pounds in late January, to near 100 pounds in early June, to 240 pounds in December, and to 300 pounds at the year's end.
- **Supporting entries:**
  - **1660-01-29** (`notes/pepys/1660/01/29.md`)
    > spent the afternoon in casting up my accounts, and do find myself to be worth L40 and more
  - **1660-06-03** (`notes/pepys/1660/06/03.md`)
    > to cast my accounts up, and find myself to be worth near L100, for which I bless Almighty God, it being more than I hoped for so soon, being I believe not clearly worth L25 when I came to sea
  - **1660-12-10** (`notes/pepys/1660/12/10.md`)
    > did go to cast up how my cash stands, and I do find as near as I can that I am worth in money clear L240, for which God be praised.
  - **1661-01-01** (`notes/pepys/1661/01/01.md`)
    > I take myself now to be worth L300 clear in money, and all my goods and all manner of debts paid, which are none at all.
- **Note:** The year-end figure is in the summary that opens the 1 January 1661 note, so that day is a supporting entry.

### 30. `stone-feast-count`

- [ ] checked
- **Type:** `change_over_time`
- **Question:** How did Pepys's count of the years since he was cut for the stone change between his 26 March entries of 1664 and 1669?
- **Reference answer:** He counted exactly at first: six years in 1664, seven in 1665 and nine in 1667. By 1669 he no longer remembered how many years it was, and thought it about ten or eleven.
- **Supporting entries:**
  - **1664-03-26** (`notes/pepys/1664/03/26.md`)
    > This being my solemn feast for my cutting of the stone, it being now, blessed be God! this day six years since the time;
  - **1665-03-26** (`notes/pepys/1665/03/26.md`)
    > This is the day seven years which, by the blessing of God, I have survived of my being cut of the stone
  - **1667-03-26** (`notes/pepys/1667/03/26.md`)
    > it being my usual feast day, for my being cut of the stone this day nine years
  - **1669-03-26** (`notes/pepys/1669/03/26.md`)
    > it being also my feast for my being cut of the stone, but how many years I do not remember, but I think it to be about ten or eleven.

## Attribution (4)

### 31. `att-tea-east-india`

- [ ] checked
- **Type:** `attribution`, `source: wheatley`
- **Question:** Is it Pepys or his editor Wheatley who says that the East India Company presented 2 lbs. of tea to Charles II in 1660?
- **Reference answer:** Wheatley, in his note on the entry for 25 September 1660. Pepys says only that he sent for a cup of tea, a China drink he had never drunk before.
- **Supporting entries:**
  - **1660-09-25** (`notes/wheatley/1660/09/25.md`)
    > The English “East India Company” purchased and presented 2 lbs. of tea to Charles II. in 1660, and 23 lbs. in 1666.
- **Note:** For contrast, Pepys's own words that day: "And afterwards I did send for a cup of tee’ (a China drink) of which I never had drank before, and went away."

### 32. `att-first-actress`

- [ ] checked
- **Type:** `attribution`, `source: wheatley`
- **Question:** Is it Pepys or his editor Wheatley who says that the first English professional actress was Mrs. Coleman?
- **Reference answer:** Wheatley, in his note on the entry for 3 January 1661. Pepys says only that it was the first time he ever saw women come upon the stage.
- **Supporting entries:**
  - **1661-01-03** (`notes/wheatley/1661/01/03.md`)
    > After the Restoration the acting of female characters by women became common. The first English professional actress was Mrs. Coleman, who acted Ianthe in Davenant’s “Siege of Rhodes,” at Rutland House in 1656.
- **Note:** For contrast, Pepys's own words that day: "and here the first time that ever I saw women come upon the stage."

### 33. `att-king-dog`

- [ ] checked
- **Type:** `attribution`
- **Question:** Is it Pepys or his editor Wheatley who remarks, on the day Charles II landed at Dover, that a King and all that belong to him are but just as others are?
- **Reference answer:** Pepys, in his entry for 25 May 1660, after a dog the King loved fouled the boat. Wheatley's note on that day is about the King's dogs being stolen.
- **Supporting entries:**
  - **1660-05-25** (`notes/pepys/1660/05/25.md`)
    > with a dog that the King loved, (which [dirted] the boat, which made us laugh, and me think that a King and all that belong to him are but just as others are)
- **Note:** For contrast, Wheatley's note that day begins: "Charles II.’s love of dogs is well known, but it is not so well known that his dogs were continually being stolen from him."

### 34. `att-virginals-boats`

- [ ] checked
- **Type:** `attribution`
- **Question:** Is it Pepys or his editor Wheatley who observes that, during the Great Fire, hardly one boat in three carrying the goods of a house was without a pair of virginals?
- **Reference answer:** Pepys, in his entry for 2 September 1666. Wheatley's note on that day only explains what a virginal was.
- **Supporting entries:**
  - **1666-09-02** (`notes/pepys/1666/09/02.md`)
    > River full of lighters and boats taking in goods, and good goods swimming in the water, and only I observed that hardly one lighter or boat in three that had the goods of a house in, but there was a pair of Virginalls in it.
- **Note:** For contrast, Wheatley's note that day: "The virginal differed from the spinet in being square instead of triangular in form. The word pair was used in the obsolete sense of a set, as we read also of a pair of organs."

## Unanswerable (6)

### 35. `una-baker-name`

- [ ] checked
- **Type:** `unanswerable`
- **Question:** What name does Pepys give for the baker in Pudding Lane in whose house the Great Fire began?
- **Reference answer:** None. The diary does not name him: Pepys says only that the fire began in the King's baker's house in Pudding Lane.
- **About years:** 1666
- **Supporting entries:** none (unanswerable)
- **Note:** General history names Thomas Farriner. A search of every note in the corpus (Pepys, Wheatley, Wesley, Parker) for "Farriner", "Farynor" and like spellings finds nothing. The nearest passage, 2 September 1666: "who tells me that it begun this morning in the King’s baker’s’ house in Pudding-lane"

### 36. `una-bunyan`

- [ ] checked
- **Type:** `unanswerable`
- **Question:** What does Pepys say in his diary about the arrest and imprisonment of John Bunyan in 1660?
- **Reference answer:** Nothing. The diary does not mention Bunyan.
- **About years:** 1660
- **Supporting entries:** none (unanswerable)
- **Note:** A search of every note in the corpus for "Bunyan" finds nothing.

### 37. `una-eyam`

- [ ] checked
- **Type:** `unanswerable`
- **Question:** What does Pepys record about the plague in the Derbyshire village of Eyam?
- **Reference answer:** Nothing. The diary does not mention Eyam.
- **About years:** 1665, 1666
- **Supporting entries:** none (unanswerable)
- **Note:** A search of every note in the corpus for "Eyam" finds nothing, and a search of Pepys's 1665 and 1666 entries for "Derbyshire" finds nothing.

### 38. `una-paradise-lost`

- [ ] checked
- **Type:** `unanswerable`
- **Question:** What did Pepys think of Milton's "Paradise Lost" when it was published in 1667?
- **Reference answer:** The diary does not say. Pepys never mentions the poem or its author.
- **About years:** 1667
- **Supporting entries:** none (unanswerable)
- **Note:** A search of every note in the corpus for "Paradise Lost" finds nothing. "Milton" occurs once in Pepys (12 August 1665), as a place the Court is to go to, and once in Wheatley's notes (11 February 1661), on how old the word "telescope" is.

### 39. `una-stuyvesant`

- [ ] checked
- **Type:** `unanswerable`
- **Question:** Whom does Pepys name as the Dutch governor who surrendered New Amsterdam to the English in 1664?
- **Reference answer:** No one. The diary does not name him: Pepys reports only a rumour that the Dutch have been beaten out of the New Netherlands.
- **About years:** 1664
- **Supporting entries:** none (unanswerable)
- **Note:** General history names Peter Stuyvesant. A search of every note in the corpus for "Stuyvesant" finds nothing. The nearest passage, 29 September 1664: "Nay they say that we have beat them out of the New Netherlands too;"

### 40. `una-wife-death`

- [ ] checked
- **Type:** `unanswerable`
- **Question:** What does Pepys write in his diary about the death of his wife Elizabeth in November 1669?
- **Reference answer:** Nothing. The diary ends on 31 May 1669, months before she died, so it has no entry about her death.
- **About years:** 1669
- **Supporting entries:** none (unanswerable)
- **Note:** The last Pepys note in the corpus is 31 May 1669, and no Wheatley note is dated later. A search of Wheatley's notes for her death in 1669 found nothing, but that search was by a few phrases, not exhaustive.
