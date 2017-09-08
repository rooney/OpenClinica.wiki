# Cosmetic changes
- [ ] When the tasks mega menu is open it is not closing in the right wait we can demo it to show you.
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [ ] After creating a study subject clear all data in the inputs. 
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [Cosmetic ] Implement new skin -> https://github.com/OpenClinica/openclinica-ux/tree/oc2017-bridge-8-23-17
   ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [Cosmetic ] On Study/Event query UI, rename Update Note and Close Note to Update and Close Query (might have already if been updated)
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [Cosmetic] Update the favicon to use the OC swoosh logo from openclinica.com. This should be carried over to the study manager/designer apps as well.
   ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [Cosmetic ] Change all hover text for queries/query icons from 'Discrepancy Note' to 'Query'
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [Cosmetic ] When updating a query, change the instructions text above the Detailed Note text box to "Respond below to update this Query:". (visible when you click the update button for subject/event query).
- [Cosmetic] Update query icons on Edit Study Subject screen (was flags, not bubbles)
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [Cosmetic ] When closing a query, change the instructions text above the Detailed Note text box to "Respond below to close this Query:". (visible when you click the close button for subject/event query).
- [Cosmetic ] Queries: Remove all column headers in summary table.
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [Cosmetic] Update Query status icon bubbles to unique colors per status (New=red, Updated=yellow, Closed=black, Closed-Modified=Gray). This should match the colors that will be updated in Enketo.
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [Cosmetic ] Put this CSS in https://github.com/openclinica/openclinica-ux/tree/oc2017-bridge-8-1-17
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- [ ] oc logo is still broken on the link referenced (demo), but looks fine on dev. (I'm assuming the updates weren't pushed to demo.)
  ##### fixed in commit 3de1dc1a0a1184f42c33208f00d026ddbbf62710
- ~~Remove the User Audit log link from the Tasks> Monitor & Manage data~~
~~- [Cosmetic]Maybe I’m a spazzy mouser, but I find that often (almost always) when I’m headed to the Tasks menu the user menu often pops down as I "drive by".~~
- ~~View by event has "initial data entry" icon for event status - should be "Data Entry Started" icon, and icon key should be displayed in the left (like it is in view by subject):
![image](https://user-images.githubusercontent.com/8669485/29742229-1c43b524-8a49-11e7-97cb-e3504c10daac.png)~~
- ~~There's too much space between buttons on Subject Matrix > View subject screen:
![image](https://user-images.githubusercontent.com/8669485/29637185-5ffaf996-8821-11e7-9edd-4050c9a5cf87.png)~~
- ~~ Alerts and Messages still says "first last" rather than the actual first name and last name of the user logged in:
![image](https://user-images.githubusercontent.com/8669485/29750077-953009f6-8b07-11e7-9e90-68a6e34ecea5.png)~~ Moved to Functional list

# After Merge on 25-Aug
 
## General/Global Comments 
- See:
 https://docs.google.com/spreadsheets/d/1KN_vTvIj7EwuPji6A9dNe999RfiWEyU45mlRwicLAl4/edit#gid=0
- The Test environment should have a marking (supplied by Caitlin) making it clear that it is not the Prod environment so people don't use it by accident. Check with Caitlin - she made a button or changed the font or SOMETHING:
![image](https://user-images.githubusercontent.com/8669485/29752415-768e9660-8b2b-11e7-862f-e39fa89e26d6.png)
- Need spacing like this on all pages of runtime.
![image](https://user-images.githubusercontent.com/8669485/29668242-718fb2f0-88ad-11e7-9a55-cd2e29aa3566.png)
  ##### fixed in commit b1583cb1a48bac0ebfaf1c95ef5923c9c3901ee4
- Click on the study name top left corrner > View an Event > View a form in the event - Metadata icon is incorrect (it shows the edit icon)
![image](https://user-images.githubusercontent.com/8669485/29742198-9f98b038-8a48-11e7-811e-977765ca894a.png)
##### fixed in commit 2d71569015127657baad0c1297f614e2273eab87
- Button in the header indicating environment should have drop-down to toggle to a different environment for that study (Test or Production).
- Mark-up level edit - see if there is a way to get our tables to look sharper. (Ben?)
- Change Study/Site: Text looks squished. Also, If a study hasn’t been published to production insert the text “not yet published” where the red circle is. The text can be red too.
![image](https://user-images.githubusercontent.com/8669485/29742240-509df8de-8a49-11e7-8c40-b446a1af7539.png)
- [Functional & Cosmetic] Tasks menu should be updated to remove unused options. It should only have these sections/options: ~~GROUPS should come off the menu.~~
![image](https://user-images.githubusercontent.com/8669485/29742206-c34e0ed8-8a48-11e7-9b92-64bddab4c285.png)
  #### fixed in commit d485d4948f3e46221c9b24b7c56d4fae13f7e0be
 - Balance 'Task' menu so items aren't overly stacked on either left or right
![image](https://user-images.githubusercontent.com/8669485/29742605-70a59f40-8a50-11e7-81a7-c746bb4cc191.png)
  #### fixed in commit 69acc34fcaedafc87366b712f966bd1ba93a964b
### Subject Matrix:
Subject Matrix > View Subject:
- Remove Locations column, make Actions header Event Actions, remove the random ; in CRF section:
![image](https://user-images.githubusercontent.com/8669485/29692178-bd780bdc-88fc-11e7-8492-da8a69b08085.png)
  #### fixed in commit 77fbc126dced8f3aafc86f12d7e703c08e9ec9af
- The hover text for Data Entry Started still says Initial Data Entry:
![image](https://user-images.githubusercontent.com/8669485/29752075-2672bd42-8b25-11e7-8afd-aa3a00c528e9.png) (in View by Event also)
   ##### fixed in commit 9303c56ae119fa777b985a0cb2424f259a10d957
- It looks like the random ; is there when no DE has been done yet. It should just be blank, but the column should be a standard width so the set of icons line up no matter what is in that column:
![image](https://user-images.githubusercontent.com/8669485/29751856-636c1378-8b21-11e7-8b7b-e1b18acfbb4d.png)
- Left banner text is messy: Different fonts and different indentation, and for some reason "scheduled" is a hyperlink (that doesn't go anywhere)
![image](https://user-images.githubusercontent.com/8669485/29742030-b0524f7c-8a45-11e7-9f27-497184a6b8ce.png)
- Subject Matrix - view a subject, then click Schedule New Event and Cancel - throws you back to the Subject Matrix; should put you back on the View Subject screen.
##### fixed in commit c78f92f8f2e17fecf5fded9c0b24b621f5f94dde
- Subject Matrix - view subject, edit event: Event-query icons look like they have a status of "closed" even when there's no query 
![image](https://user-images.githubusercontent.com/8669485/29742277-0b5a54f6-8a4a-11e7-91f4-a50ad2888b5f.png)
 #### fixed in commit 756a6d1c0822479a65091ee96ff606985fc936a6
- Subject Matrix > view a subject: CRFs are listed in the order they were added to the event in sbs, 
![image](https://user-images.githubusercontent.com/8669485/29715184-307d6d9e-8974-11e7-829e-e8c792c9be13.png)
but if I view by event, CRFs are listed in reverse order:
![image](https://user-images.githubusercontent.com/8669485/29715131-0a22a33a-8974-11e7-9ce4-775ce1c92572.png)
- Sidebar doesn't populate PI or IRB approval date - did we get rid of those in sbs? If so, they should be removed here. If not, why aren't they populating?
![image](https://user-images.githubusercontent.com/8669485/29742074-6cdb7902-8a46-11e7-82c9-c5a3625b8720.png)
#### fixed in commit 21d8ae680dd076d8bae81ddafacfd5ee40be306f
- Subject Matrix > Add New Subject - border is layered:
![image](https://user-images.githubusercontent.com/8669485/29742093-cc88d836-8a46-11e7-9832-ec7b9a0fbe46.png)
  ##### fixed in commit 8e8ea633c3f391533053b41cee9baf58f96bc9b8
- Subject Matrix > Add New Subject AND Tasks> Add Subject should display same screen, which should appear as follows (only better aligned):
![image](https://user-images.githubusercontent.com/8669485/29742097-01c49ed6-8a47-11e7-8678-7fd4f590d9c3.png)
  ##### fixed in commit e580732c3db8ca9ff9564f3125c53182287987f3
- Subject Matrix - hover over each status icon. There should be a space between the : and the status - fixed on some statuses, not fixed on others:
![image](https://user-images.githubusercontent.com/8669485/29741968-b77239b2-8a44-11e7-8c47-8e59f6c8788f.png)
similarly...
- Subject Matrix > click on a non-repeating event icon and a repeating event icon - Status text is inconsistent; repeating event has the text bold and has an extra space before the colon; non-repeating event needs a space after the colon.
![image](https://user-images.githubusercontent.com/8669485/29751763-01739b74-8b20-11e7-868a-8e4804347eea.png)
   ###### fixed in commit 28c7837214655a112d0046685a41b51b165fdc7e
- Subject Matrix>View a subject>Subject Record link>Edit - flag should be query bubble:
![image](https://user-images.githubusercontent.com/8669485/29742110-2ff76b80-8a47-11e7-9415-6dc5b2e6dd30.png)
   #### fixed in commit d3fe0f75db993a99a2f30f610cc383560e78f920
- Subject Matrix>click a scheduled event>view/enter data. Side bar should not have location, and form icons should be aligned:
![image](https://user-images.githubusercontent.com/8669485/29742124-6a711e00-8a47-11e7-9b87-371f0de1d71f.png)
  #### fixed in commit 087528a4c7f799f80cd6c68379457a52067ef2a6
- Subject Matrix >  Schedule Event (also in View by Event > Schedule Event)
0 is auto-populated in minutes field after clicking "Proceed to enter data"- should be blank so user can easily move on to DE. Even if a valid time (e.g. 11:11 is entered, the minutes are reset to 0 and the same message displays. Can't get to the DE screen): Also - flags are displayed rather than bubbles.
![image](https://user-images.githubusercontent.com/8669485/29714671-262a7fe6-8972-11e7-995d-eed9ff7887ae.png)
- Subject Matrix > Click a scheduled Event icon > enter/edit data:
Location should be removed
Status for Initial data entry should be DE Started (orange box/pencil)
Title Initial Data Entry should be Data Entry (or should it be "Last Modified by:"?)
Scroll bar should be removed
![image](https://user-images.githubusercontent.com/8669485/29750284-f17ddde8-8b0a-11e7-86ef-0f435a8e26f7.png)
Side bar for that same window - replace initial data entry icon with DE Started icon
![image](https://user-images.githubusercontent.com/8669485/29742146-c330126c-8a47-11e7-9c2a-cedd6620663d.png)
- Subject Matrix > View by Event has same icon for unscheduled event and CRF not started - may need new icon from Caitlin?
![image](https://user-images.githubusercontent.com/8669485/29742511-981024bc-8a4e-11e7-8c32-0ccf21afeeae.png)
- Subject Matrix - action icon for reassign - Caitlin submitted an icon update:
I made a new icon for this called "icon-reassign3" - will be in a new font file in the next commit
This icon should also be replaced in the following screens:
Subject Matrix > View a subject > Reassign CRF to new version AND
Tasks>CRFs>Batch CRF version migration
- Subject Matrix > View a subject > migrate a CRF to a new version > select the new version and continue - table looks odd: it has vertical divider lines, but not horizontal divider lines:
![image](https://user-images.githubusercontent.com/8669485/29753073-d0c71ce0-8b37-11e7-8f25-a83b65a13f6f.png)

- Subject Matrix > View a subject > click Global Subject Record link, then Edit Record - Flag should be replaced with empty query bubble:
![image](https://user-images.githubusercontent.com/8669485/29750452-ce2091b2-8b0d-11e7-86a1-e7ffa37b5ea0.png)
When I cancel out of the Edit screen, it returns me to Administer Subjects. Should return to View Subject Record screen (where I was prior to clicking Global Subject Record/Edit)
   #### fixed in commit 756a6d1c0822479a65091ee96ff606985fc936a6
- This has been an issue for a long time, but thought I'd mention it...Subject Matrix > View a subject > CRFs are listed in order 1,2,3,4. Enter data into CRF 1. It returns you to the View subject record, but now the CRFs are listed in order 2,3,4,1. This has been a point of confusion for site users in 3.x for some time- if we can take it out, let's!
- Tasks >Schedule Event - Flags should be empty query bubbles. Also, for start date/time, the asterisk should be next to the start date field (time is not required, but start date is.)
![image](https://user-images.githubusercontent.com/8669485/29741639-1ee6c316-8a3f-11e7-8769-3dcd05cc9ad6.png)
   #### fixed in commit ff53949ed5fabcb89b9eb3782e4068c4722581db 
### - Queries and Queries Window:
- Event-level Query window now lists the user(s) in assign to drop-down, but shows "first last" instead of user's first name and last name:
![image](https://user-images.githubusercontent.com/8669485/29750333-e11e9c3e-8b0b-11e7-83b9-5471a677ff61.png)
#### fixed in commit ef5117dd23f5cb4301d54872393a04db7ffc178d
### - Queries Window - Summary table too wide.
Icons are incorrect (e.g., "new" with an empty bubble (meaning not yet created)
![image](https://user-images.githubusercontent.com/8669485/29741391-bcf22d30-8a39-11e7-8aff-7e73627fbf10.png)
#### fixed in commit ef5117dd23f5cb4301d54872393a04db7ffc178d
- [Cosmetic (but should be fixed! ] When I click Show More in Queries, one column header is: "Discrepancy Note Bean .created Date"
![image](https://user-images.githubusercontent.com/8669485/29742306-cbb4e978-8a4a-11e7-9e52-1a205f6759fb.png)
-Closed Modified has wrong font in queries detailed table.
![image](https://user-images.githubusercontent.com/8669485/29742448-7636a114-8a4d-11e7-9db7-dde175b238b4.png)
  #### fixed in commit 3f14ea8eab86f94749f6eafc2c4a025df40f8e80

### - Create Dataset:

- Tasks>Create Dataset>start to build a dataset...font sizes in selection area are inconsistent: 
![image](https://user-images.githubusercontent.com/8669485/29741434-f09ba39a-8a3a-11e7-936a-fad228a67ec1.png)
(though I went in later, and they were consistent - I guess they're inconsistently inconsistent)
![image](https://user-images.githubusercontent.com/8669485/29741858-dd90f20c-8a42-11e7-86c4-7f146a1f5c93.png)
   #### fixed in commit 3d9f869115778aa55713c52d86d212fee84e489a

- Tasks>Create Dataset>start to build a dataset...select some items>in left selection bar, select View Selected Items.
Group attributes should be removed
Interviewer fields should be removed
Event Location should be removed
![image](https://user-images.githubusercontent.com/8669485/29741475-9516b7e8-8a3b-11e7-8962-bf801dc02048.png)
   #### fixed in commit e367209344a1d44f8a29b528cf1fc5b72a324a78

- Tasks>Create Dataset...get to the end - alignment of selections and radio buttons is messy:
![image](https://user-images.githubusercontent.com/8669485/29742254-8a91e92e-8a49-11e7-90a8-0f71006e9087.png)
   #### fixed in commit 5bcdd763d54db22847995caebfddce7e46e88975

- Tasks>Create Dataset...workflow should be removed (from all screens)
Also...there are scroll bars on many screens that are not needed  and should be removed.
![image](https://user-images.githubusercontent.com/8669485/29741525-f77d4ba8-8
![image](https://user-images.githubusercontent.com/8669485/29741614-bd2fec4c-8a3e-11e7-94a8-4f5b344b76c9.png)
a3c-11e7-9b77-38d5584d41e9.png)

-Tasks>Create Dataset - create a dataset, click Go back to dataset - old delete icon should be replaced with new one:
![image](https://user-images.githubusercontent.com/8669485/29741905-accbdee2-8a43-11e7-950d-b980876d3ed9.png)
   #### fixed in commit 3f14ea8eab86f94749f6eafc2c4a025df40f8e80

## Tasks>Sites

- Tasks>Sites>Edit a site>Expand one of the events:
Remove Double Data Entry and Password Required
Not sure if SDV status should stay or go (since this can't be set at the study level)
![image](https://user-images.githubusercontent.com/8669485/29753832-b9d9d454-8b47-11e7-992e-e9ff59a7611a.png)
   #### fixed in commit f32ba695edfb559f634fcbefdd4b97870aeaffe7
