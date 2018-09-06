## Ideas from last year

* Adding more metadata to OSM exports so that people can see what it was edited last 
* Default tile that new mappers use as a tutorial - there is automatic validation so that new mappers can get feedback right away 
* ~~New tab for validation instructions~~
* How to get people to validate more?
* ~~Automated notices to people who have made lots of edits to suggest that they become validators - provide link to instructional page~~
* Badges, points, leaderboards for validators (but these need to be somewhere that the general community checks) 
* ~~Maybe people just need to be asked (perhaps many feel like they aren’t ready)~~
* Paid validators?
* ~~Companies doing paid validation~~
* ~~Hiring interns to do validations~~
* Link to OMSCha in new editor 
* Walkthrough targeted to rural Africa rather than suburban America
* Train more people on imagery interpretation 
* More awareness about the validation issues (ie. lack of validators)?
* ~~Validation Fridays~~
* Post profiles about top validators 
* Focus on creating good projects so that initial mapping is better (less need to extensive validations) 
* Validation with “authoritative data” from official sources (eg. stats Can) But, OSM doesn’t have a platform for respecting authoritative data 
* Walkthrough for new validators (instructional step by step) 
* Better allocation of resources: get the right people looking at the right map features so that mapping and validation is more efficient 
* “Completeness score” for how well regions have been mapped
* Also show the progress over time - what is the standard shape of growth 
* Places where the data users (those in the field) can provide feedback 
* Can be used to catch common mistakes that others might not be able to see
* More conversations between data users and those on the technical side 
* Increase retention of mappers - a lot of people only map once on the HOT TM and never return, which means they don’t ever get better at mapping and bad data gets added frequently.
* Make it easier or more obvious to add their email address. Then they’ll get pinged if their square is validated or invalidated. Make the “Contact Info” box open by default instead of a separate button to open it. Perhaps a dialog box or a step in the sign up workflow. Make sure mapathon organizers talk about it up front. Maybe add it to the instructions for anyone organizing a mapathon. “First, let’s all add our email address to your user profile.”
* Nothing happens when you reach intermediate or advanced. Send messages to them and/or pop-ups or something. “Congrats! You are an intermediate mapper! Here are more things you can do” or “you’re 10 changesets from Intermediate, keeping!” or something. If you’re Advanced, get a “you should validate” message encouraging them to do it and teaching them how https://github.com/hotosm/tasking-manager/issues/796
* Add QA warnings to the TM. For example, Osmose warnings? https://github.com/hotosm/osm-tasking-manager2/issues/910 
* Don’t let new people validate — I’ve seen brand newbies validating bad work


## Poll voting

![](https://github.com/mataharimhairi/images/blob/master/TM-DesignWorkshop.png)


## Idea sketching

### Automated project wide validation

* Validate vs invalidate sequence 500m x 500m
* Tasking manager : 
1. validate hard part first
2. different imagery
3. automated go-registrate
4. detect tiles really off (orientation, geometry, square, circula)

### Ability to use JOSM validation tool in TM

* Automated validation tool for iD : 
1. basic validation requirement before save (square building, missing tag)
2. draw the user back to check the flagged items (not auto fix)
Affects learning as well as quality control
* Prompt/alert to save/check after so many nodes
* Tasking manager approves validation
* No need for validation
* Remote mapper becomes a validator
* Add in filters
* Recovering data in case of power cut or crash
* JOSM : automatic paint styles loaded

### Add quality assurance warnings such as Osmose

* Make quality checks tool faster (real time)
* Instant notification
* Micro tutorials
* On the spot validation
* Learning through doing
* Tool tips
* Classification of errors
* Validation at iD editor
* Important not to alienate new mappers
* Local knowledge validation
* Option to create project specific tutorials
* Integration of OSMCha
* Quality score

### More training on imagery interpretation 
* Captcha style training tool
* Improve communication of road types 
* Separate tasks for roads + buildings (larger squares)
* Multiple imagery options in the tasks
* Add pictures of roads and bridges into training
* Local knowledge pics of what is and what isn't

