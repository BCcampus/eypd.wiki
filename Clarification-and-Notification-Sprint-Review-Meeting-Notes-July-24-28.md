This Sprint Review Meeting included discussion about the Sprint July 24- 28 summarized web development for the last three weeks.

**August 3, 2017**
Update
#191
#198
#112
#203
are going back to the Product Backlog.

Going live on production are 
#192
#206
#194
#112
#177
#202
#176


***



July 24-July 28
**Positive Results:**
Lots of refinements were completed to clarify user navigation. 

**Challenges:**

* Issue #198 Post An Event Form: Confirmation Message for Uploading a Graphic 
(see additional notes copied from Alex below).
* Some development issues (over the last three weeks) took longer than expected.
 
**Next Steps:**
Brad was asked to review some of the development work completed by Alex. 
Alex requested that all "Done" items that are to go live (some items after Brad's review) to be put in the "Live" column. 


Details About #198
@kathreenriel After trying a couple of ideas, I did not find a satisfactory solution. While the functionality is simple, the implementation is tricky. We need to find a reliable way of detecting, and then updating the page with a confirmation message when the media managers "Save Banner Image" button is clicked. (This button inserts an image with a custom class of "banner" into post content).

Thinking ahead:
I also realized we don't currently provide the user with an option to remove the banner image (should be created as a new issue). For that, we'd need to add a way of detecting changes in the content editor, and if no banner image is present, to remove the confirmation message. (This would likely require using javascript to detect changes to the content on keystrokes, testing to see if the banner image is present.)

Explore Alternatives:
I'd like to see if @bdolor has any ideas with either creating this functionality with featured images, but I'll list the reason we got away from that here:

Featured images weren't working in the media manager when using the front-end form. (they are not being associated with the events they were creating.)
Could't find a way of setting the Media Manager panel to default to the "Featured Image" tab.
Difficulty detecting when a featured image was added to a post that hasn't yet been created on the front-end form, and displaying the confirmation message.





