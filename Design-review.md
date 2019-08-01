# UX and user journey: Global changes - draft design 

Format:
----
## Item - 
(TRR = Reviewed with Tom Russell by phone on Friday) 
**What it does?**

**Example**

**How it works**

**What else needs to be done**

**Db work**

----

## User journey - TRR - Key
**What it does?**
Streamlines the user experience by reducing step from viewing to editing. On load all categories are collapsed. On opening category the fields which have map colours/styles attached are visible. Clicking on those changes map style and prompts user to click building to edit.

**Example**
Remove 'view map' stage and load straight on 'view data' page. 

**How it works**
On initial load a building is preselected (UCL Senate house?). This displays the current edit page (graphics to be refined). 

## Colour all/any - TRR - Key

**What it does?**
For selected fields entered on the website a colour map is provided which updates when you enter/change data. Where we don't colour all we send an acknowledgment to thank user and let them know data was captured.

**Example**
Similar UI/UX to current like me and location, for each piece of data added the colour tint updates after you hit save. Some maps use tint some use different colours. 

**How it works**
Questions;
1. How and when to change what is shown, on save display updated map.
- Colours for fields
- Impact on scalability and performance 

**What else needs to be done**
Choose colours
Associate map style with field
Tom, we also talked about limiting tile zoom in edit, this seems sensible on many levels.

## Multiple fill tool (in progress) - TRR - Key
**What it does?**
Takes category/selected fields and then applies them to multiple footprints.

**How it works**
See Github 

## Edit history - TRR - not key for launch
**What it does?**
Show last edit for selected fields (Polly query on how a viewer sees last n edits) 

**Example**
When viewing the building data you also see the date of last edit (day/month/year?) and who made the edit. Is there a risk of disclosing personal data here, ie does the edit get logged as the team or individual (individual makes sense)

**How it works**
Database last edit log for field is called and displayed by the field.

**What else needs to be done**

## Declarative flow - TRR - Key

**What it does?**
If you enter one field, related fields are enabled and become visible and act as prompt to complete the category.

**Example**
Planning category; Only show 3 main fields for category, if you enter one of these others appear based. How does that interact with map style shown.  

**How it works**
1. Click on field
2. Map style changes as colour any/all
- On save map updates, colour changes
- Next field becomes extra fields become visible
- User can tab to next changing map style to field style, is removing colour completely or just changing tint. Categorical categories (age and community) more complex than location / like me example.

## Full verification - not key for launch
**What it does?**
A tick box applied to designated fields to allow users to verify the data and or data source. Works in combination with soft verification. If more than 5 verifications, overwrite of field triggers moderation process, unless building is demolished.

**Example**
Building date is 1850, user sees the date and also original user is `18th_century_team` user confirms the 1850 date and verifies.

**How it works**
Tick box next to field(s). Monitor for user engagement over first 6 months, this is very useful for those looking at the data out if it's used. 

**What else needs to be done**
Database fields, would need extra field for every applicable field.  

## Soft verification - not key
**What it does?**
Shows edit history ,see last edit item for details. 

## Source 
**What it does?**
Allows source to be added for designated field. Harness declarative function by prompting (requiring?) the source to be added. This works in combination with related edit. Design option for each field, after entering data prompt for source on required fields. After entry source is hidden by default but can be viewed. 

**Example**
I enter the date, I'm then prompted/required to pick my source from the drop down, if url then I'm asked to input this. If entering different date to one already shown previous source is archived, ie you can't attach new date without updating source.

**How it works**
As above, front end work to make function. Db to set up fields for categories. 

**What else needs to be done**
Setup declarative system.


## Related fields / related edit - not key
**What it does?**
Gives prompt that if you've filled in one field you'll maybe know the other ie roof form / roof material. 

## Related pairs - TRR (in progress?) Polly ? 

**What it does?**
Collects demolition history and use history, json b list. Which logs this. Refer to Github issue #266 

**How it works**

**What else needs to be done**

**Db work**
Db trigger to populate field 

## Feature tour / overlay introduction - TRR - Key

**What it does?**

On first sign in overlay feature tour, many open packages for this. Also offer video/GIF guide as some people prefer that and easy to share on social media etc.  

**Example**
https://stackoverflow.com/questions/23363529/client-side-feature-tour-tutorial-instructional-overlay-system

**Back end cookie session**
Required to know first visit or dismissed

## Moderation mechanism for free text 

**What it does?**
For the few free text options we have (mainly design team and building name). We need moderation mechanism so that when text entered it is passed for moderation before being visible, once moderated it is accepted and locked. This links to drop down and auto complete, if a new source is added and accepted that should then be available as autocomplete/drop down in available fields.


## Linked fields filter - TRR - not key 

**What it does?**
Sets restriction on what can be entered into related field. Needs careful think through to prevent unexpected restrictions, review what fields this would apply to.

**Example**
Roof type and roof material, if flat roof can only be certain material type. 

**Db function**
None needed?

**Front end function** 

----

# Post October, features to consider, future proofing 
 

## Filter any / global search - How do we do this, key long term.
**What it does?**
Displays map filtered by a specific field in the database

**Example**
Show me every victorian building or mosque 

**How it works**
Elastic search box, see superset table example. Enter multiple items, these get passed to db as sql search (danger of injection attack, use autocomplete to validate and reject text?) 

**What else needs to be done**
Big item

#f0011_ColouringLondon