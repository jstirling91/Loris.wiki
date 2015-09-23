#LORIS Test Plans

##Table of Contents

- [BrainBrowser](#brainbrowser)
- [Behavioural Feedback](#bvl)
	 - [Mechanics](#bvl_mechanics)
	 - [Content](#bvl_content)
	 - [Display](#bvl_display)
	 - [Permission](#bvl_permissions)
	 - [Creating/Editing Threads](#bvl_editing)
- [Access Profile](#access_profile)
- [Candidate Parameters](#cand_para)
	- [Information](#cand_para_info)
	- [Update Info](#cand_para_update)
	- [Proband Information](#cand_para_proband)
	- [Update Proband Info](#cand_para_probandU)
	- [Family Information](#cand_para_family)
	- [Add Family Info](#cand_para_familyA)
	- [Participant Status](#cand_para_part)
	- [Update Participant Status](#cand_para_partU)
	- [Consent Status](#cand_para_cons)
	- [Update Consent Status](#cand_para_consU)
- [Configuration](#config)
- [Conflict Resolver](#conf_res)
- [Create Timepoint](#create_timepoint)
- [Dashboard](#dashboard)
- [Data Integrity Flag](#DTI)
- [Data Team Helper](#DTH)
- [Data Dictionary](#data_dict)
- [Dicom Archive](#dicom_archive)
- [Document Repository](#doc_repo)
- [Examiner](#examiner)
- [Final Radiological Review](#FRR)
- [Genomic Browser](#genom)
- [Help](#help)
- [Imaging Browser](#img_browser)
	- [Front Page](#img_browser_front)
	- [ViewSession / Volume List](#img_browser_sess)
	- [Main Panel](#img_browser_main)
	- [MRI QC](#img_browser_mri)
	- [Visit Level QC](#img_browser_visit)
- [Imaging Uploader](#img_upload)
- [Instrument Builder](#instrument_builder)
- [Instrument List](#inst_list)
- [Instrument Manager](#inst_manager)
- [MRI Violations](#mri_viol)
- [New Profile](#new_prof)
- [Next Stage](#next_stage)
- [Reliability](#reliability)
- [Statistics](#stats)
	- [Demographic](#stats_demo)
	- [Behavioural](#stats_behav)
	- [Reliability](#stats_rel)
	- [MRI](#stats_mri)
- [Survey](#survey)
- [Timepoint List](#timepoint_list)
- [Training](#training)
- [User Account](#user_account)
	- [Edit User](#user_account_edit)
	- [My Preferences](#user_account_pref)
	- [Reset Password](#user_account_pass)
	- [Request Account](#user_account_req)
		- [Request Account Form](#user_account_req_form)
		- [Approving new User Account Request](#user_account_req_approve)
	- [Lost Password](#user_account_lost)



## <a name="brainbrowser"></a>BrainBrowser Test Plan

1. Load BrainBrowser by clicking on the chosen minc file.
	- [ ] check

2. Navigate on all three views (sagittal, coronal and axial). 
    - [ ] Check that coordinates updating while moving cursor. 
    - [ ] Check that slices are updated in the other views correctly 
        -> if move toward the nose, should also see the nose in the other views
        -> same for top of the head 
        -> same for left-right orientation

3. Check that the filename is displayed on top of the control box (below three views)
	- [ ] check

4. Check coordinates 
    - [ ] Enter world coordinates and check that the cursor moves across the volume. 
    - [ ] Enter voxel coordinates and check that the cursor moves across the volume. 
    - [ ] Enter 0, 0, 0 as voxel coordinates (should bring the cursor to the bottom left of each view).

5. Check all color maps
    - [ ] Grey (should be that color by default
    - [ ] Spectral
    - [ ] Thermal
    - [ ] Green
    - [ ] Blue

6. Check threshold options
    - [ ] Enter different values in the threshold text boxes
        -> Check that it changes the intensity of the images.
        -> Check that the slider is updated. 
    - [ ] Move the min and max button on the slider 
        -> Check that the intensity changes.
        -> Check that the values are updated in the text box.

7. Test "View slices" buttons (Sagittal, Coronal and Axial)
    - [ ] Should give a screenshot of all slices within the selected orientation.

8. Close BrainBrowser window
	- [ ] check

9. Load BrainBrowser by clicking on the "BrainBrowser Volume Viewer" link below the pic.
    - [ ] Repeat 2 to 7 steps.

10. Load BrainBrowser using the "Add panel" checkbox (on the left of the pic) and the “3D only” button (left panel). 
    - [ ] Should display only the selected image(s), no overlay. 

11. Repeat 2 to 7 steps on each displayed volume. 
    - [ ] Check that it updates only the appropriate image.

12. Click on the “Sync Volumes” button (top of the page). 
    - [ ] Repeat 2 to 4 on each displayed volume. 
        -> Should update coordinates and view for all volumes together.

13. Close BrainBrowser window. 
	- [ ] check

14. Load BrainBrowser using the “Add panel” checkbox (on the left of the pic) and the “3D overlay” button (left panel). 
    - [ ] Should display the selected images plus the overlay.

15. Repeat 2 to 7 steps on each displayed volume. 
    - [ ] Check that it updates only the appropriate image.

16. Click on the “Sync Volumes” button (top of the page). 
    - [ ] Repeat 2 to 4 on each displayed volume. 
        -> Should update coordinates for all volumes.

17. Test the “Blend” option (text box and slider) on the overlay. 
    - [ ] Check that it switches display between the different volumes
    - [ ] Check that it updates the slider and text box respectively.

##<a name="bvl"></a>Behavioural (BVL) Feedback Test Plan
*Note: this file is stored in modules/candidate_list/test/ for now.*

###<a name="bvl_mechanics"></a> Module mechanics: 
1. Verify that clicking pencil icon in top menu bar will pop up BVL Feedback window and display appropriate content from and BVL Candidate/Timepoint/Instrument/Subtest page
	- [ ] check
2. Verify that upon clicking the pencil icon again, the bvl feedback pop-up re-appears and behaves normally as you navigate through Loris's BVL side (per Synced content section below)
	- [ ] check

### <a name="bvl_content"></a>Synced content - Pop-up and main window content
3. Verify that upon clicking a link in feedback window (to an instrument, timepoint), main Loris browser window will reload with appropriate page (e.g. aosi form).  Verify this works moving through various links/levels e.g. candidate list, timepoint list, instrument list and back again.
	- [ ] check
4. Verify that when navigating from candidate list to timepoint list to instrument list to instrument forms, and back and forth, in the main Loris browser window - Feedback window should reload to follow with appropriate feedback detail/links at each level.
	- [ ] check

### <a name="bvl_display"></a>Content display:
5. Verify that all feedback threads/data are accurate at candidate-list, timepoint-list, instrument-list and instrument-form levels, on several candidates.  Compare to back-end table contents.
	- [ ] check
6. Is feedback status accurate in Feedback columns in Candidate List, Timepoint List, and INstrument list pages?  Does it change when Feedback status changes?
	- [ ] check   
7. Verify that links work inside Bvl Feedback popup window for/on DCCID, visit label, instrument etc
	- [ ] check

### <a name="bvl_permissions"></a>Permissions: 
*This section should be revisited when permissions are re-done.  Soon.*

8. Verify that own-site feedback data is Viewable { to everyone - no permission restrictions at present. Try accessing via Stats Bvl/Completion links. These permissions should be fixed.}
	- [ ] check
 
9. Verify that own-site feedback data Editable IFF has permission bvl_feedback
	- [ ] check

10. Verify that Other sites feedback data viewable IFF has permission:access_all_profiles
	- [ ] check

11. Verify that Other sites feedback data editable IFF has permission:access_all_profiles ** should be changed to superuser
	- [ ] check

### <a name="bvl_editing"></a>Creating/Editing feedback threads: 
12. Create new feedback thread.  Does it save? Does it display in table at bottom?
	- [ ] check
13. Verify that adding a new feedback thread will not save if Comment field is blank - should give error message and not save. 
	- [ ] check
14. Change type of feedback in an existing thread - does it save? 
	- [ ] check
15. Verify that adding a new comment to an existing thread does not overwrite old comments. After saving should appear in table below, organized with previous entries for that thread (not just in chronological order as most recent feedback update). 
	- [ ] check
16. Change QC status. Does it save?
	- [ ] check
17. Change Action Required status. Does it work?
18. Make sure dropdowns are populated with appropriate data e.g. instrument field names.
	- [ ] check
19. "Close all threads" button (doesn't actually work but not sure this features is desirable anymore - no need to flag for bug fixes for now)
	- [ ] check

##<a name="access_profile"></a>Access Profile Test Plan:

1. Access access profile page, ensure that it renders.
	- [ ] check
2. Verify that either the permission access_all_profiles or data_entry is required for access the page
	- [ ] check
3. Verify that if data_entry and not access_all_profiles permissions, can only see subjects from own site.
	- [ ] check
4. Check that initial filter state is Site = user site and Subproject = All
	- [ ] check
5. Select a site from site filter, filter, ensure that results filtered
	- [ ] check
6. Verify advanced/basic filter toggle works.
	- [ ] check
7. Verify advanced filters are expanded on page load when an advanced filter is set, and collapsed otherwise
	- [ ] check
8. Check that each dropdown has the correct options.
	- [ ] check
9. Test each filter individually
   - [ ] Site
   - [ ] DCCID
   - [ ] PSCID
   - [ ] Subproject
   - [ ] Project
   - [ ] Scan done
   - [ ] Participant Status
   - [ ] Gender
   - [ ] Number of visits
   - [ ] Date of birth
   - [ ] Latest Visit Status
   - [ ] Feedback
10. Click "Clear Form" and ensure filters are reset to same state as #2.
	- [ ] check
11. Ensure that columns are sortable by clicking on them.
	- [ ] check

12. Filter for Scan done. Ensure that "Yes" link points to correct scan in imaging browser
	- [ ] check
13. Ensure PSCID link points to correct timepoint_list page
	- [ ] check
14. Ensure that for candidates with feedback, feedback column is displayed and in the correct colour
	- [ ] check
15. Enter wrong PSCID/DCCID combination and click Open Profile. Ensure that you get an error.
	- [ ] check
16. Enter correct PSCID/DCCID combination and ensure that it loads correct timepoint_list page
	- [ ] check
17. Remove  access_all_profiles permission  and ensure that PSCID links are *not* clickable.
	- [ ] check
18. Change useEDC and useProjects config variables to false and ensure filters are removed from menu.
	- [ ] check

## <a name="cand_para"></a>Candidate Parameters Test Plan

1. Check Permissions. Try removing each of these permissions/conditions one at a time. You should not be able to access the page
	- [ ] data_entry
	- [ ] unsend_to_dcc
	- [ ] having the same site as the candidate you are accessing	
2. Make sure that the candidate date of birth and gender, shown in the table at the top of the page, match what is stored in the candidate table for this given candidate.
	- [ ] check
3. Click on the Return to Timepoint List button and ensure it goes to the correct timepoint list page.
	- [ ] check

### <a name="cand_para_info"></a>Candidate Information Panel
4. Confirm that all the fields in this panel correspond to what's stored in the candidate table.
	- [ ] PSCID
	- [ ] Caveat Emptor flag for Candidate
	- [ ] Reason for Caveat Emptor flag
	- [ ] Additional Comments for flag
	- [ ] Comment
5. Click on update Candidate Info and make sure it takes you to the correct form for that candidate
	- [ ] check

### <a name="cand_para_update"></a>Update Candidate Info
6. For each field, change it and make sure that it saves when the "Save" button is clicked. Do each field one at a time. Should you be able to save the Caveat Emptor Reason without the Caveat Emptor flag set?
	- [ ] check
7. If you set the Caveat Emptor flag to Yes, check that a reason must be specified. If the reason is set to other, check that an explanation must be provided.
	- [ ] check
8. Check that the return candidate info button is working.
	- [ ] check
9. Check if your changes are displayed in the Candidate Information panel
	- [ ] check
10. Add fields to the parameter_candidate table and check if it shows up on this page
	- [ ] check

### <a name="cand_para_proband"></a>Proband Information Panel
11. Check that the proband section only shows up if "show proband section..." is set to true in the configuration module.
	- [ ] check
12. Proband GUID, DoB Proband and Proband Gender should match what is stored in the candidate table. (Note: I don't even have Proband GUID in my table. It says "array" for this field on the module front-end. Perhaps it should take a different action.)
	- [ ] check
13. Check that the age difference in months between the candidate and proband is correct.
	- [ ] check
14. Remove the proband DoB. Check that the age difference field says that the age difference could not be calculated.
	- [ ] check
15. Click on Update Proband Info and make sure that it goes to the correct form for this candidate
	- [ ] check

### <a name="cand_para_probandU"></a>Update Proband Info
16. For each field, change it and make sure that it saves when the "Save" button is clicked. Do each field one at a time.
	- [ ] check
17. Try entering two different DoB and make sure an error appears if that is done.
	- [ ] check
18. Try entering only one DoB and make sure an error appears if that is done.
	- [ ] check
19. Try changing the DoB. Ensure that the age difference in the Proband Information Panel gets recalculated
	- [ ] check
20. Check that the return candidate info button is working and that any changes you have made are now showing up.
	- [ ] check

### <a name="cand_para_family"></a>Family Information Panel
21. Check that the family panel only shows up if "Use family ID" is set to true in the configuration module.
	- [ ] check
22. Check that these family members match what can be found in the family table.
	- [ ] check
23. Click on the add family button and ensure that it takes you to the appropriate form.
	- [ ] check
24. Click on the DCCID and check that it takes you to the family members candidate profile.
	- [ ] check

### <a name="cand_para_familyA"></a>Add Family Info
25. Try changing the family member ID to an ID that does not exist and make sure that an error appears.
	- [ ] check
26. Try changing the family member ID to an ID that does exist. Save without specifying the relationship type. An error should appear.
	- [ ] check
27. Enter the candidate's DCCID as the family member ID. Enter a relationship type. Make sure that an error appears. 
	- [ ] check
28. Enter a valid DCCID as the family member ID and a relationship type. Check that these values are saved when the save button is clicked.
	- [ ] check
29. Check that the return candidate info button is working.
	- [ ] check
Note: Is there no way to edit/remove a family member from the front-end?

### <a name="cand_para_part"></a>Participant Status Panel
30. Ensure that this panel shows all status changes for the participant
	- [ ] check
31. Click on the update participant status button and ensure that it takes you to the appropriate form. 
	- [ ] check

### <a name="cand_para_partU"></a>Update Participant Status
32. Change the participant status and try to save it. See if it is successful.
	- [ ] check
33. Change the participant status to inactivate or incomplete and do not edit the specify reason input. Try saving the form and ensure that an error appears
	- [ ] check
34. Try editing the Comments field and saving
	- [ ] check

### <a name="cand_para_cons"></a>Participation Consent Status Panel
35. Add a new consent type following the Developer's guide. Does it show up in this panel when you refresh the page?
	- [ ] check
36. Does the consent info shown in this table match what is stroed in the participant_status table?
	- [ ] check

### <a name="cand_para_consU"></a>Update Consent Info
37. Check that there is a set of form inputs for each type of consent. Does your new type of consent you just added appear here, with form inputs?
	- [ ] check
38. Try updating the consent information. Do not fill out all required fields. Ensure that an error appears when you try to save.
	- [ ] check
39. Try entering two different dates for the date of consent. Make sure that an error appears when you try to save.
	- [ ] check
40. Try entering two different dates for the date of withdrawal of consent. Make sure that an error appears when you try to save.
	- [ ] check
41. For each of the date fields, try entering only one part of the date (eg. the year). Make sure there is an error when you try to save.
	- [ ] check

##<a name="config"></a>Configuration Test Plan

1. Verify that Config module appears in Admin main menu only if the user has permission "config".
	- [ ] check
2. Verify that you can only load the configuration module if the user has permission "config".
	- [ ] check
3. Click on all the drop down arrows to see if they expand sections properly.
	- [ ] check
4. Check that each leaf field has a form area to edit the configuration value. If there is no form area, check that there is at least a button to add a field.
	- [ ] check
5. Go through each field in the configuration module. For each field where there is a single text area to enter data, try changing the value and pressing enter. The page should refresh and you should be able to check to see if the value changed. Try to see if the change actually affected LORIS in some way. For example, for the project description in the dashboard settings, go to the dashboard to see if the project description actually changed.
	- [ ] Changing the base path will break LORIS, so keep this in mind
6. For each of the fields in the configuration module that have the "Add field" button, are configuration values that allow multiple entries. For each of these fields:
	- [ ] try clicking the "Add field" button to see that this adds a new field to enter data. Enter data and press enter. When the page refreshes, check that the data saved
	- [ ] try deleting a field with the "Remove" link. When the page refreshes, check that the field was in fact deleted
7. Verify that Help section content and Developer's guide is complete, accurate and up-to-date.
	- [ ] check

##<a name="conf_res"></a>Conflict Resolver Test Plan

1. Menu item and permissions
 - [ ] a. Menu item 'Clinical > Conflict Resolver' appears for users with permission 'Resolving conflicts'
 - [ ] b. Menu item loads the module page.
 - [ ]c. Check for existence of 'Resolving conflicts' permission checkbox on 'User Accounts > Edit User'.
    Verify that the permission works as expected (hides menu item and blocks page access).
2. Verify the following conditions a required for creation of new unresolved conflict
   to be instantiated in the module table:
 - [ ] a. double data entry active on instrument
 - [ ] b. Instrument time-point must be entered twice.
 - [ ] c. Mismatch of values on a given field
3. Correct display of Unresolved conflicts:
 - [ ] a. Table displays list of unresolved conflicts
 - [ ] b. The 'Correct answer' field has dropdown menu containing a list of options for each row.
 - [ ] c. Save & Reset buttons at bottom of table
 - [ ] d. Pagination [1 | 2 | 3 ...] appears at top and bottom when n > 25, and it works.
4. Correct display of Resolved conflicts:
 - [ ] a. Use 'resolved conflicts' tab to switch views.
 - [ ] b. Table displays resolved conflicts
 - [ ] c. Field 'Corrected answer' has a value.
5. Filter for the specific parameter (Choose the one that applies):
  - [ ] Select the right instrument from the 'All Instruments' drop-down
  - [ ] Input the right DCCID
  - [ ] Input the right PSCID
  - [ ] Select the right Site that applies
  - [ ] Select the right Visit-label
  - [ ] Check that buttons work: 'show data', 'clear form'
  - [ ] Verify that filters work as expected - inspect the results table.
6. Operation of resolving conflict and saving data should work as follows:
 - [ ] On Unresolved conflicts tab, set value of dropdown lists to accepted value.
    (Note: use paper form or other reference to resolve correct value.)
 - [ ] Press 'Reset' button to verify it resets dropdown menus.
 - [ ] Enter correct answers for several rows.
 - [ ] Press 'Save' button to save. Page will reload.
 Ensure the changes take effect:
 - [ ] Check database to verify that submitted values have been properly saved.
 - [ ] Click on 'Show Data' And the conflict should not longer appear.
 - [ ] Also check and make sure that the instrument and its corresponding DDE are updated accordingly.
 - [ ] Ensure if Date_taken is changed, the candidate age in the instrument is updated accordingly
 - [ ] Make sure the scoring_fields are re-calculated in the given instrument once the conflict is resolved.

##<a name="create_timepoint"></a>Create Timepoint Test Plan:

1. Access a candidate that does not have all timepoints from project created
   from Access Profile and click "Create time point"
    - [ ] check
2. Choose a subproject from dropdown.
   Ensure that page reloads with subproject selected and also a list of visit
   labels if <labelSet> is set in the config.xml and a textbox otherwise.
    - [ ] check
3. If visit label is a textbox, ensure that an error appears if the <regex>
   specified in the config file does not pass.
4. Ensure that an error appears if the visit label already exists for the
   candidate.
    - [ ] check
5. Click create time point without choosing visit. Ensure there's an error.
    - [ ] check
6. Choose visit label to be created and click "Create Time Point".
   Ensure that you get a page saying creation was successful.
   Click on "Click here to continue" link and ensure that it brings you back
   to timepoint list page for that candidate (with new timepoint created)
    - [ ] check
7. Repeat the steps above after creating a New Candidate.
    - [ ] check
8. Check that page is inaccessible if either the user does not have data_entry
   permission or the user and candidate are not the same site.
    - [ ] check

##<a name="dashboard"></a>Dashboard Test PLan

1. Log in. Note the time. Log out and log back in after 2 minutes. Check that welcome panel info is correct. 
    - [ ] check
2. Make sure there is no recruitment target set in the configuration module. Check that an incentive to define a 
  recruitment target is displayed in recruitment panel
    - [ ] check
3. Put a recruitment target in the configuration module and check that the info in the recruitment panel is correct.
    - [ ] check
4. Switch to site breakdown and check that info in recruitment panel is correct.
    - [ ] check
5. Create a candidate and assign it to any site. Inactivate it. Make sure it is NOT taken into account in the gender
   breakdown view (recruitment panel). 
    - [ ] check
6. Check that site breakdown view (recruitment panel) is correct.
    - [ ] check
7. Check that scans per site (study progression panel) view is correct (scan dates and scan numbers).
    - [ ] check
8. Check that recruitment per site view is correct (study progression panel).
    - [ ] check
9. Verify that for a user with 'Edit imaging browser QC status' permission the My Tasks panel reports the number of new
   scans (i.e. the number of scans on the MRI browser page for which QC status has not been set). Check that site 
   displayed is always 'All'. Click on this task and verify that you go to the MRI Browser page. 
    - [ ] check
10. Verify that for a user with 'Resolving conflicts' permission the number of data entry conflicts is reported in the 
    My Task panel. If the user also has 'Across all sites access candidates profiles' then the site displayed is 
    'All', otherwise it is set to the site the user belongs to. The number of data entry conflicts is the number of 
    entries in the Unresolved tab of the Conflict Resolver page. Click on this task and check that you go to the 
    Conflict Resolver page.
    - [ ] check
11. Check that for a user with 'Data Entry' permission, the number of incomplete forms (instruments with Data Entry 
    set to 'In Progress') is displayed in the My Tasks panel. If the user also has 'Across all sites access candidates 
    profiles' then the site displayed is 'All', otherwise it is set to the site the user belongs to and only the 
    candidates that belong to the user's site are considered for the computation of the number of incomplete forms. 
    Clicking on this task should take you to the BVL statistics page, with the stats filtered according to the user's 
    site (or without any filter if the user has 'Across all sites access candidates profiles' permission). 
    - [ ] check
12. Verify that for a user with 'Can edit final radiological reviews' permission, the number of radiological reviews 
    to do is displayed in the My Task panel. Site displayed is always 'All'. The number of radiological reviews is 
    the number of entries on the Radiological Review page for which Review Done is not set (i.e. 'No' is chosen in 
    the Selection Filter for the Review Done entry). Clicking on the task should take you to that page, with the 
    Selection Filter set correctly.
    - [ ] check
13. Verify that if a user has 'Across all sites create and edit user accounts' permission, the number of pending 
    account approvals is displayed in the My Task panel. This should be the number of entries in the User Account 
    page with the following Selection Filter: Site set to 'All' and Pending Approval set to 'Yes'. The Site displayed
    will always be 'All'.Check that you are taken to that page (with the Selection Filter correctly set) when you 
    click on the task. 
    - [ ] check
14. Verify that if a user has 'User Management / Survey Participant Management' permission, the number of pending
    account approvals is displayed in the My Task panel. This should be the number of entries in the User Account 
    page with the following Selection Filter: Site set to the user's site and Pending Approval set to 'Yes'. The
    Site displayed will be the user's site. Check that you are taken to that page (with the Selection Filter 
    correctly set) when you click on the task. 
    - [ ] check
15. Verify that a user with 'Violated Scans: View all-sites Violated Scans' permission has a task with the number
    of violated scans displayed. This is the number of entries on the MRI Violated Scans page. The Site displayed will
    always be 'All'. Check that clicking on the task takes you to the Violated Scans page.
    - [ ] check
16. Verify that if a user has the 'View and upload files in Document Repository' or 'Delete files in Document Repository'    
    permission, the latest documents to have been edited or uploaded in the document repository are displayed (4 at most)
    in the Document Repository panel. Clicking on a document will display it in the browser. Clicking on the Document
    Repository button takes you to the Document Repository page.
    - [ ] check
17. Check that if a document notification occurred since the last login, it is labeled as 'New' in the Document 
    Repository panel.
    - [ ] check
18. Check that a 'New' notification is not labeled 'New' anymore after login in again.
    - [ ] check
19. Check performance on a large dataset (like IBIS) to make sure the dashboard page displays within a reasonable 
    amount of time.
    - [ ] check
20. When there are no candidates registered (i.e. first time install), the system should display a message indicating
    that there are no candidates in the DB yet instead of showing the candidates chart.
    - [ ] check
21. When there are no scans done, the system shoudl display a message indicating that no scans were made instead of 
    showing the scans chart.
    - [ ] check

##<a name="DTI"></a>Data Integrity Flag Test Plan

1. User has access to Data Integrity Flag if he/she has permission “data_integrity_flag”
    - [ ] check
2. Check that tab exists on a default install
    - [ ] check
3. Check that results are being shown/populated in the bottom table
    - [ ] check
4. Check that the filters work, it’s not letting me choose other instruments under certain conditions, also <All Instruments> in the Selection Filter is shown twice
    - [ ] check
5. Ensure that upon selecting the right visit-label the corresponding instruments will show up
    - [ ] check
6. Ensure that the right users show up for the dropdown
    - [ ] check
7. GUI(especially tables,buttons) needs to be updated
    - [ ] check
8. Check that the form dropdowns are correct(Visit, Instrument, Date, Flag Status, Comment) and that the form saves the values into the table below
    - [ ] check
9. Verify that the data in the table below are showing the right results
    - [ ] check

##<a name="DTH"></a>Data Team Helper Test Plan:

1. Access data_team_helper module
    - [ ] check
2. Choose a visit label and instrument and click "Show Data"
    - [ ] check
3. Ensure that Conflict/Incomplete Candidate/Link to BVL Feedback links point to the correct place.
    - [ ] check
4. Ensure that feedback status is correct.
    - [ ] check
5. Ensure that Current data_entry status percentage is correct for the given visit.
    - [ ] check
6. Click on a field label and ensure that it downloads CSV of the data.
    - [ ] check
7. Select "All Instruments" for a visit label and repeat steps 3-5
    - [ ] check
8. Perform a query that returns a row with a link to BVL feedback. Click on the click to edit the feedback QC
   status and change its value. Save the data and close the popup. Make sure that the DQH result table has been 
   updated for that row (i.e. reflect the new Feedback status). Click on the feedback link again and check that 
   the QC status has also been updated in the popup window. 
    - [ ] check

##<a name="data_dict"></a>Data Dictionary - Test Plan
                                            
1. Check that you have access to the Data Dictionary if the user has one or more of these permissions: 
   data_dict, data_dict_edit or superuser.
    - [ ] check
2. Check that the instruments combo box contains all the instrument names.
    - [ ] check
3. Perform various searches and validate the results. Use any combination of the available search criteria. Make sure
   that when performing a keyword search the algorithm takes column Name, SourceField and Description into account. 
   Make sure that when you choose "Empty" in the Description combo box, all the rows returned have an empty description.
    - [ ] check
4. Check that the table can be sorted according to any column (ascending and descending), except column 'No'.
    - [ ] check
5. Check that pushing the Clear button sets the Description search field to 'All', the Instruments search field to 
   'All instruments', clears the search keyword text field and performs a search with these criteria. Validate the
   results.
    - [ ] check
6. Check that if (and only if) you have the 'data_dict_edit' permission you can edit the Description field. Edit a 
   description, access the Candidate Profile page and access the Data Dictionary page again. Make sure the edit was 
   saved.
    - [ ] check
7. Check that you can navigate through the search result pages (both by clicking in the numbers and arrows in the 
   upper right corner of the table).
    - [ ] check
8. Make sure that search keywords are not case-sensitive and that when you specify more than one keyword, the search 
   returns entries that match the whole string.
    - [ ] check

##<a name="dicom_archive"></a>Dicom Archive Test Plan

1.  Access the 'Dicom Archive' under 'Imaging' Tab and check to see if the user has permission
    - [ ] check
2.  Click on 'Selection Filter' to show and hide the Filter options
    - [ ] check
3.  Choose a parameter from the 'Selection Filter' that applies:
     - [ ] Select the right 'Site'
     - [ ] Input the right 'Patient Name'
     - [ ] Input the right 'Date of Birth'
     - [ ] Input the right 'Archive Location'
     - [ ] Input the right 'PatientID'
     - [ ] Input the right 'Gender'
     - [ ] Input the right 'Acquisition Date'

4.  Click on 'Clear Form' to make sure the previously entered data can be erased
    - [ ] check
5.  Click on 'Show Data' so that relevant info, as well as the number of 'subject selected' should show up
    - [ ] check
6.  Click on 'View Details' under Metadata to view the Details of MRI Scan
    - [ ] check
7.  Under 'View Details' Check to make sure all the specific parmaeters are Populated
    - [ ] check
8.  Under 'View Details' Click on 'Acquisition ID' to view the violated scans (if there are any)
    - [ ] check
9.  Under 'View Details' Click on 'Show/Hide Files' to view a list of all Dicom Files for the given patient
    - [ ] check
10. Under 'View Details' Click on 'Show/Hide metadata' to view the details of the metadata file
    - [ ] check
11. Make sure that the value of 'Patient ID' column is 'INVALID-HIDDEN' if the patient-name does not match the 
regex in the config.xml
    - [ ] check
12. Click on 'View Images' to acess the Imaging-Browser for the given subject
    - [ ] check


##<a name="doc_repo"></a>Document Repository Test Plan

1. User has access to document repository iff he/she has permission “Access all documents” or is the super user.
    - [ ] check
2. Create a category and a sub category.
    - [ ] check
3. Check that the comments for a category are displayed properly. Also check that they can be edited/added.
    - [ ] check
3. Upload/delete a file.
    - [ ] check
4. Edit document property and save. Check that changes were saved properly.
    - [ ] check
5. Download a file and check content.
    - [ ] check
6. Add files in repository to test search according to file name, file type, version, site and uploaded by.
    - [ ] check
7. Check that expand/collapse works for non-empty categories. Check that when performing a search, the categories
   containing the resulting files (and only those) are automatically expanded
    - [ ] check
8. Check that if a category contains special characters (e.g. space, dot or comma) it can be expanded.
    - [ ] check
9. Add two files with the same name but with different contents in two different categories. Verify that, when 
   downloaded, their contents are different.
    - [ ] check
10. Edit a file in the repository: check that “Last modified on” date is updated.
    - [ ] check
11. Upload a file using another user and then update it. Check that “Last updated by” field is updated.
    - [ ] check
12. User A edits a file. User B tries to delete the same file in the meantime. Check that he can't.
    - [ ] check
13. Check that preference “Receive Document Repository Notifications” works.
    - [ ] check
14. Check that performance is OK with large number of files.
    - [ ] check
15. Check that if you have the 'Receive document repository notification' activated you will receive an email each 
    time one of the following event occurs:
       - Addition, deletion or modification of a file
       - Addition of a category.
    Also check that the www address contained in the notification email is correct.
    - [ ] check
16. Check that the following settings are in /etc/php5/apache2/php.ini:
      session.gc_maxlifetime 10800
      max_execution_time  10800
      upload_max_filesize 1020M
      post_max_size   1024M
    - [ ] check

##<a name="examiner"></a> Examiner module - Test Plan 

1. User can view certification module IFF has permission (12) "certification"
    - [ ] check
2. All Filters work; sorting by column headers works
    - [ ] check
3. Use "Add Certification" button to add a certification, with and without specifying examiner name, measure
    - [ ] check
4. Edit/update existing examiner certification
    - [ ] check
5. User can View certifications from other sites IFF has permission (13) "certification_multisite"
    - [ ] check
6. "User can Add certifications for other sites IFF has permission (13) "certification_multisite"
    - [ ] check
7. User can Edit examiner certifications for other sites IFF has permission (13) "certification_multisite"
    - [ ] check
8. Add Examiner dialog works properly: drop-downs populated appropriately, data saves
    - [ ] check
9. Saving and resetting form works
    - [ ] check
10. For projects with certification enabled, on instruments requiring certification, check that Instrument form(s) are populating examiner field only with certified examiners.  
    - [ ] check
11. Modify examiner certifications, re-load instrument form, and check that the examiner fields are re-populating appropriately.
    - [ ] check
12.	Test cross-project "Enable Certification" config option  - e.g. turn it off and check that non-certified examiners get populated on certification-marked projects
    - [ ] check
13.	Test "Project Certification" config option
    - [ ] check
14.	Test Certification instruments list
    - [ ] check
15.	Check for examiners over multiple projects
    - [ ] check
      
##<a name="FRR"></a>Final Radiological Review Test Plan

1. Try to access the Final Radiological Review menu item. You should only be able to see the menu item if you have the edit_final_radiological_review or the view_final_radiological_review permission.
    - [ ] check
2. Clicking on the menu item should bring you to the radiological review menu filter page. You should only be able to access this page if you have view_final_radiological_review permission.
    - [ ] check
3. Test the filter. Try each filter separately (by clicking the 'Show Data' button) and ensure the table is filtered properly.
	- [ ] Site
	- [ ] Conflict between final and extra reviews
	- [ ] Review Done
	- [ ] SAS (Subarachnoid Spaces)
	- [ ] Results
	- [ ] Finalized
	- [ ] Conflict between any reviews
	- [ ] Visit Label
	- [ ] Project
	- [ ] PVS (Perivascular Spaces)
	- [ ] Exclusionary Status
4. Try the search keyword filters and ensure they are working.
	- [ ] Search keyword in Comments
	- [ ] PSCID
	- [ ] DCCID
5. Fill out some of the filters and click the "Clear Form" button. It should reset the form.
    - [ ] check
6. Click on the arrow in the top right corner of the filter form and make sure the filter form area collapses.
    - [ ] check
7. For each column header in the table, check that it is clickable, and sorts the table on that column.
    - [ ] check
8. Look at the data in the table and check that it is consistent with the data stored in the database.
    - [ ] check
9. The values in the PSCID column should be hyperlinks. Try clicking on the links. Make sure that it takes you to the appropriate final radiological review page (right candidate and right visit). You should only be able to access these pages if you have the view_final_radiological_review permission.
    - [ ] check
10. On one of these final radiological review pages, check that the Imaging Browser and Original Radiology Review links are working.
    - [ ] check
11. In the form area, try filling out each of the form boxes and pressing the "Save" button. The page should refresh. Ensure that the values were saved. You should only be able to save values if you have the edit_final_radiological_review permission.
    - [ ] check
12. Check that the Site Review column data matches what is in the database.
    - [ ] check
13. Check that a conflict message appears if there is a difference between the Final and Extra reviews.
    - [ ] check
14. Check that a conflict message appears if there is a difference between the Site and Final reviews.
    - [ ] check
15. Alter one of the form fields and save the form. Check that a new row is added to the change log, documenting the change.
    - [ ] check

##<a name="genom"></a>Genomic Browser module - Test Plan

1. Verify that module is listed under the Tools menu only if the user has genomic_browser_view_site or genomic_browser_view_allsites permission.
    - [ ] check
2. Verify that module loads only if the user has genomic_browser_view_site or genomic_browser_view_allsites permission.
    - [ ] check
3. Verify that module loads only data from user\'s own site unless they have genomic_browser_view_allsites permission.
    - [ ] check

For each tab (CNV,SNP): 
4. Do the table columns sort upon clicking on the column headers?
    - [ ] CNV
    - [ ] SNP
5. Test all filters. Does the "Show data" button apply filters correctly?
    - [ ] CNV
    - [ ] SNP
6. Does the "Clear Form" button reset all filters? (except for user-site filter)
    - [ ] CNV
    - [ ] SNP
7. Does the dropdown "Display:" filter work? The "Summary fields" option should display a dozen columns in the data table; "All fields" should show many more columns.   
    - [ ] CNV
    - [ ] SNP
8. Apply a Candidate or Gene filter, then click on a different tab (CNV/SNP).  Verify that the filter still applies.
    - [ ] CNV
    - [ ] SNP

##<a name="help"></a>Help Module Test Plan

1.  Click on help button at the top. Contextual pulldown should appear.
    - [ ] check
2.  Verify that help is in fact contextual, reflecting current LORIS page contents.
    - [ ] check
3.  Click Close Button. Ensure it closes.
    - [ ] check
4.  Test Steps1-3 for various pages.
    - [ ] check
5.  Ensure Last update is visible at bottom and accurate.
    - [ ] check
6.  Ensure content is properly scrollable.
    - [ ] check
7.  Reopen. Click Edit button to ensure that you are taken to Edit Help section.
    - [ ] check
8.  Edit text and click Save. Ensure content was properly updated, then click return to
    the page that you were viewing. Also Edit title and test. Click on help button and
    verify content was updated and Last update is accurate
    - [ ] check
9.  Go back to the page editor and test returning to previous page button.
    - [ ] check
10. Test the Admin Help Editor module.
    - [ ] check
11. Test filter to ensure that it filters properly
    - [ ] check
12. Test clear filter button.
    - [ ] check
13. Test links to topics, both parent and subtopic.
    - [ ] check
14. Repeat testing procedure for the each form page.
    - [ ] check
15. Ensure permission for Edit Help is working properly.
    - [ ] check
16. Sort all header columns.
    - [ ] check
17. Check multiple pages links.
    - [ ] check
18. Check filter expansion.
    - [ ] check
19. In the help editor, examine a topic that has project specific help text and make sure
    that this is the help text that is displayed in the result table and not the generic help
    text.
    - [ ] check
20. Go to the access profile page (or any other page). Click the help icon in the upper right corner
    and edit the help text. When taken to the edit help text page, click on the help icon in the
    upper right corner and click the Edit button again. Click the 'Return to edit help content'
    and afterwards on the 'Return to Access Profile'. Make sure you are taken to the Access Profile page.
    - [ ] check
21. Test Reset Button - In the Help Editor , add content and click on Reset. Make sure the none of the recent changes were
    saved and the page reloads with the default content.
    - [ ] check
22. Test Preview Button - In the Help Editor, update title , content and click on the Preview buttong. Make sure
    the recent changes are visible in the help side panel. Continue updating the content and click review button should
    show the latest help content in the side panel.
    - [ ] check

##<a name="img_browser"></a> Imaging Browser test plan
	
###<a name="img_browser_front"></a>A. Imaging Browser front page
1. User can load Imaging Browser module front page IFF has permission imaging_browser_view_site or imaging_browser_view_allsites
    - [ ] check
2. User can see other sites Imaging datasets IFF has permission imaging_browser_view_allsites. User can see only own site Imaging datasets IFF has permission imaging_browser_view_site.
    - [ ] check
3. Test that all Filters work.  Upon first loading, Site filter should be set to own site 
    - [ ] check
4. Test Selection Filter buttons: Show data and Clear filters (button missing!)
    - [ ] check
5. Test column table is sortable by headers
    - [ ] check
6. Test that Links work, to correct dataset (selected/native)
    - [ ] check

###<a name="img_browser_sess"></a>B. ViewSession / Volume List 
7. Sidebar:  all links work 
    - [ ] check
8. 3d panel overlay etc - they work.  add panel checkbox works
    - [ ] check
9. "Visit Level Feedback" - pops up QC window (see section D below)
    - [ ] check
10. Visit level QC controls (Pass/Fail, Pending) viewable to all, editable IFF permission imaging_browser_qc
    - [ ] check
11. Save button appears IFF permission imaging_browser_qc
    - [ ] check
12. Test Save button works 
    - [ ] check
13. Verify Visit-level QC controls and comments can be deleted/unchecked/emptied and saved
    - [ ] check
14. Test Breadcrumb link back to Imaging Browser
    - [ ] check

###<a name="img_browser_main"></a>C. Main panel:  per acquisition:
14. Files can be downloaded (links clickable) only IFF has permission (future feature not implemented yet)
    - [ ] check
15. Scan-level QC flags (Selected, pass/fail, Caveat emptor) viewable to all, modifiable iff permission imaging_browser_qc
    - [ ] check
16. Selected:  can be set back to Null (blank)
    - [ ] check
17. Selected:  cannot be set to t2 if the scan is a t1 (future feature)
    - [ ] check
18. BrainBrowser link works (launches window)
    - [ ] check
19. Link to Comments link works (launches window)
    - [ ] check

###<a name="img_browser_mri"></a>D. MRI-QC : Scan-level (Link to Comments) dialog window
20. Viewable by all, editable IFF permission imaging_browser_qc
    - [ ] check
21. Comments save, checkboxes save, dropdown values save
    - [ ] check
22. Both save buttons work
    - [ ] check
23. Comments can be deleted (field cleared). checkboxes, dropdown values too. 
    - [ ] check

###<a name="img_browser_visit"></a>E. Visit-level QC feedback dialog window
24. editable IFF permission imaging_browser_qc
    - [ ] check
25. Comments save
    - [ ] check
26. Both save buttons work (top and bottom)
    - [ ] check
27. Comments can be deleted (field cleared). 
    - [ ] check

##<a name="img_upload"></a>Imaging upload module - [ ] Test plan
                                    
1. Check that you have access to the MRI upload page if you have either the mri_upload or superuser permission.
    - [ ] check
2. Check that when accessing the MRI Upload page, the search result table displays all the uploads done for all users.
    - [ ] check
3. Check that the visit label combo box contains all the possible visit labels (taken from Visit_Windows mySQL table).
    - [ ] check
4. Try uploading an invalid file (a .jpg or .txt) with syntactically correct CandID, PSCID and visit labels. Make sure
   an appropriate message is displayed in the Console Output at the top of the page.
    - [ ] check
5. Upload a tar.gz file that is not a valid DICOM archive and specify syntactically correct CandID, PSCID and visit 
   labels. Make sure an appropriate message is displayed in the Console Output at the top of the page.
    - [ ] check
6. Execute step 4 again, but with a .tgz and .zip file.
    - [ ] check
7. Upload a valid, anonymized .tar.gz DICOM archive with the correct CandID, PSCID and visit label. Verify that the 
    - [ ] check
   file appears in the table after loading is complete. 
8. Click on the show-data buttona and check the contents of the upload table after the successful upload done in 6.
   Make sure all fields are correct. Also check that:
       - [ ] the Tarchive info column contains a link to the DICOM archive page with the details of the archive displayed.
       - [ ] if the minc inserted column contains something, then it will be a clickable number (link) that takes you to 
         the MRI Browser page with all the valid scans loaded in the result table.
       - [ ] check that mins created >= min inserted. If there is difference between the number in the minc created and 
         min inserted columns, then check that the invalid MRI scans appear on the MRI violations page.
9. Go to the Candidate Profile page and search for the candid of the candidate to which the scan belongs. Make sure 
   that column scan done is set to yes. Click on the 'Yes' link and verify that it takes you to the Imaging Browser
   page with all the valid scans for this candidate loaded in the result table.
    - [ ] check
10. Go in the the profile details for the candidate found in step 8 and go into the visit table. Check that the MR 
    Scan done column is set to 'Yes' for the visit at which the scan was done. Click on the Yes link and make sure 
    you are taken to the Imaging Browser page with the valid scans performed for that candidate at that visit loaded 
    in the result table.
    - [ ] check
11. Go the the MRI upload page and search for the upload done in step 6 using (in turn) the CandID, PSID and visit 
    label. Verify that the upload done in step 5 is shown in the table each time. 
    - [ ] check
12. Repeat steps 7-11 but with a .tgz and .zip file.
    - [ ] check
13. Upload a valid, anonymized .tar.gz DICOM archive but with a CandID that does not match the one in the archive 
    (PSCID and visit label should be correct though). Check that an appropriate message is written in the Console 
    Output.
    - [ ] check
14. Upload a valid, anonymized .tar.gz DICOM archive but with a PSCID that does not match the one in the archive 
    (CandID and visit label should be correct though). Check that an appropriate message is written in the Console 
    Output.
    - [ ] check
15. Upload a valid, anonymized .tar.gz DICOM archive but with a visit label that does not match the one in the 
    archive (CandID and PSCID should be correct though). Check that an appropriate message is written in the Console 
    Output.
    - [ ] check

##<a name="instrument_builder"></a>Instrument builder Test Plan

1.  Create Instrument
    - [ ] a. Add Header
    - [ ] b. Add Label
    - c Add Scored Field
        - [ ] 1 Validate that this requires both QuestionName and QuestionText
    - d. Add Textbox
        - [ ] 1 Validate that this requires both QuestionName and QuestionText
    - e. Add Textarea
        - [ ] 1 Validate that this requires both QuestionName and QuestionText
        - [ ] 2 Validate that not_answered option is added in the linst file for this question
    - f. Add Dropdown
        - [ ] 1 Validate that this requires both QuestionName and QuestionText
        - [ ] 2 Validate not_answered option is added as last dropdown option in the linst file
           for this question
    - g. Add Multiselect
        - [ ] 1 Validate that this requires both QuestionName and QuestionText
        - [ ] 2 Validate not_answered option is added as last dropdown option in the linst file
            for this question
    - h. Add Date
        - [ ] 1 Validate that this requires both QuestionName and QuestionText
        - [ ] 2 Validate not_answered option is added as last dropdown option in the linst file
            for this question
        - [ ] 3 Validate adding range (startyear-endyear)
    - i. Add Numeric
        - [ ] 1 Validate that this requires both QuestionName and QuestionText
        - [ ] 2 Validate adding range
    - [ ] j. Add Blank Line
    - [ ] k.  Add Page break
2. Edit DatabaseName and Question in the table directly and check if it sticks
    - [ ] check
3. Preview Instrument
    - [ ] check
4. Add Rules
    - [ ] check
5. Save Rules file
    - [ ] check
6. Validate Instrument (Does not save if there is a same QuestionName twice)
    - [ ] check
7. Save Instrument file
    - [ ] check
8.  Re-load existing instrument
    - [ ] a.  Add questions
    - [ ] b. Save instrument file and ensure new changes are reflected in the file
9. Install and test instrument and rules implemented
    - [ ] check
10. Test functionality on mutiple broswers.
    - [ ] check
  
##<a name="inst_list"></a>Instrument List Test Plan

1. Verify that update of current stage status requires (data_entry and the proper CenterID) OR if current stage is Approval, then only permission bvl_feedback is necessary to update current stage status
    - [ ] check
2. Verify that instrument in list directs to corresponding instrument page
    - [ ] check
3. Verify that the flags' values(Data Entry,Administration,Feedback,Double Data Entry Status) for each instrument in the list is showing up appropriately
    - [ ] check
4. Verify that Double Data Entry is available if it is enabled for that instrument, no link if not enabled
    - [ ] check
5. Verify that the meta data for the candidate/visit is correct - eg DoB, Gender, Visit Label, Visit Status, etc
    - [ ] check
6. Verify that BVL QC flags are working and only available if has bvl_feedback permission
    - [ ] check
7. Verify that Visit can only be set after Data Entry (and DDE if applicable) is complete and conflicts are resolved
    - [ ] check
8. Verify that BVL QC flags should not be modifiable if Visit has not been marked Pass/Fail (i.e. completed)
    - [ ] check
9. Verify if Current Stage is Not Started, Start Next Stage is available if valid Timepoint
    - [ ] check
10. Verify that Send to DCC is only available after Visit is marked as Pass/Failure/Withdrawal, and that user has 'send_to_dcc' permission
    - [ ] check
11. Verify that 'unsend_to_dcc' permission is necessary to unsend to DCC
    - [ ] check
12. Verify that breadcrumbs work
    - [ ] check
13. Verify that values are correct for Visit Window
    - [ ] check

##<a name="inst_manager"></a>Instrument Manager Test Plan

1. User has access to Instrument Manager if he/she has permission “superuser”.
    - [ ] check
2. Check that tab exists on a default install (for superusers).
    - [ ] check
3. Check that the warning text above is accurate for both with and without the directory writable by Apache. The select file/upload button should only be there if it's writable.
    - [ ] check
4. Verify GUI is updated, menu tabs are working.
    - [ ] check
5. Take a sample .linst instrument file with a variety of field types (dropdown, number, textbox).  Upload in Instrument Manager.
Check that instrument gets installed properly - instruments/ tables_sql/ . 
Also check the paths in the code - eg uploaded instruments in the instruments directory with right permissions.
    - [ ] check
6. Check generate_tables_sql_and_testNames.php was performed on the instrument and output(logfile and tables: instrument_subtests, test_names, instrument table itself) was generated correctly.
    - [ ] check
7. Check that instruments' metadata in the table displayed in Instrument Manager are labeled accurately.
    - [ ] check
8. Take a second sample .linst instrument file, load it via the Instrument Manager.  
Then alter the linst file so that it doesn't exactly match the instrument table already loaded in mysql.  (type, number of fields, fieldname spelling)
Check that function CheckTable performs the appropriate checks (catches these discrepancies) on the instrument builder files and validates them properly - 
eg "Table Valid" column is valid when instrument fields match up and "Pages Valid" is valid when subpages are valid.
    - [ ] check

##<a name="mri_viol"></a>MRI Violations Module Test Plan:

1.  Check user access. Permission – `Violated Scans: View all-sites Violated Scans`
    - [ ] check
2.  Check Selection Filter results for each of Patient Name, File Name,
    Series Description or Scan Type, Time Run, Type of Problem, SeriesUID
    - [ ] check
3.  Filter for scans that violate MRI Protocol violation (Type of Problem : Could not identify scan type)
    Ensure link under Problem column goes to MRI Protocol Violations page with correct scan information
    set in the filters
    - [ ] check
4.  MRI Protocol Violations page check Selection Filter results for each of DCCID, PSCID, PatientName, SeriesUID,
    Time Run, Series Description
    - [ ] check
5.  MRI Protocol Violations page - ensure first table displays all valid protocols
    for the study
    - [ ] check
6.  MRI Protocol Violations page - displays header information of violated scan
    - [ ] check
7.  MRI Protocol Violations page - allows editing of protocol table with permission 'Violated Scans: Edit MRI            protocol table'.
    Edit values in the protocol table and verify it is saved in the database.
    - [ ] check
8.  Verify one or two of the scans in the second table and ensure it indeed violates mri protocol.
    - [ ] check
9.  Filter for scans that violate MRI check  (Type of Problem : MRI Protocol Check violation). Ensure link
    under Problem column goes to MRI Protocol Check Violations page with correct scan information
    - [ ] check
10. MRI Protocol Check violation page check Selection Filter results for each of Tarchive ID, PatientName, CandID
    DICOM Series UID
    - [ ] check
11. MRI Protocol Check violation page - click on link under PatientName column, should go to Dicom Archive for the
    patient
    - [ ] check
12. Upload scan that violates protocol and ensure it shows up in the module
    - [ ] check
13. Upload scan that violates protocol check and ensure it shows up in the module
    - [ ] check

##<a name="new_prof"></a>New Profile Test Plan:

1. Access New Profile page and ensure that it renders.
    - [ ] check
2. Access with useProjects on/off and ensure that the field appears/disappears
    - [ ] check
3. Access with useEDC on/off and ensure that the field appears/disappears
    - [ ] check
4. Ensure that you get an error if dates don't match (both DoB and EDC)
    - [ ] check
5. Ensure that you get an error if any field is missing.
    - [ ] check
6. Ensure that all valid fields added creates a new candidate with autogenerated PSCID (if PSCID generation is "sequential").
    - [ ] check
7. Change PSCID generation configuration to "user". Ensure that you get an error if an invalid PSCID entered (and not if a valid PSCID is entered)
    - [ ] check

##<a name="next_stage"></a>Next Stage Test Plan:

1. Create a new candidate and create new timepoint for them.
    - [ ] check
2. Click "Start Visit Stage" on left of instrument_list ensure that page
   renders.
    - [ ] check
3. Ensure that stage can only be started with the data_entry permission
   and for candidates at the user's site.
    - [ ] check
4. Ensure that you get an error if dates do not match.
    - [ ] check
5. Ensure that you get an error if scan_done missing
    - [ ] check
6. Create a timepoint where the age (date entered minus DoB) falls within the
   AgeMin and AgeMax for a test_battery. Ensure that those instruments are
   inserted (for the correct subprojectID).
    - [ ] check
7. Create a timepoint where there is a test_battery entry for the
   Visit_label and start the stage. Ensure that those were inserted into
   the battery, and NOT the ones based on age.
    - [ ] check
8. Ensure that any instruments in test_battery with firstVisit='Y' where
   inserted if and only if it's the first timepoint started. Ensure that
   firstVisit='N' instruments are inserted if and only if it is NOT the
   first timepoint started, and firstVisit=null whether or not it's the
   first time point.
    - [ ] check
9. Ensure that if a CenterID is set for a row in the test battery, the
   instrument is inserted for candidates at that centerID (if Visit_label
   or Age are correct.), and not other centers.
    - [ ] check
10. Ensure that if Active='N' for an instrument in the test_battery it is
    NOT inserted even if other criteria pass.
    - [ ] check

##<a name="reliability"></a>Reliability Test Plan

1. Selection Filter: Try filtering by Subproject, Site, Instrument, Gender, Invalid Candidate, DCCID, PSCID, Site or Reliability and Visit Label – make sure both “Enter” and “Show Data” work to show results
    - [ ] check
2. Make sure “Clear Form” resets back to blank DCCID; Blank PSCID, your “site” and all other fields read “All”, and that is reflected in the list of Log Entries below
    - [ ] check
3.  Make sure all columns sort both ascending and descending
    - [ ] check
4. Swap Candidates : try swapping both different combinations of PSCID and visit lables and try a couple of different instruments.
   - [ ] a. Swapping should not be allowed if user is a different site than candidate
   - [ ] b. Swapping should not be allowed if candidates does not have instrument for that visit
   - [ ] c. Swapping should not be allowed if candidates are from different sites
   - [ ] d. Swapping should not be allowed if Reliability score exists for candidate

5. Click a PSCID and should be directed to an instrument specific reliability form, fill out fields and hit “save data” and double check that it was saved
    - [ ] check
6. Check that the hide arrows work in selection filter and swap candidates
    - [ ] check
7. Add/change reliability threshold for instrument in the config file and verify that the Reliable column changes appropriately.
    - [ ] check

##<a name="stats"></a>Statistics Test Plan

1. Check that you can only access the page if you have the data_entry permission.
    - [ ] check
2. Try clicking on all the tabs. Do they appear to be working?
    - [ ] check
3. On each page, check that tables are aligned and look good, and columns and rows are properly/adequately labelled.
    - [ ] check

###<a name="stats_demo"></a> Demographic Statistics
4. Click on the Demographic Statistics tab. For the general statistics table, compare the data in the table to that in the database to ensure that it is being queried correctly.
    - [ ] check
5. Check the general statistics filters. Try filtering by both site and project separately. Check that the filters only apply to the general statistics table.
    - [ ] check
6. In the breakdown table, try filtering by each of the different instruments. Does each filter appear to be working? Check that it only applies to the breakdown table.
    - [ ] check
7. For the gender breakdown, compare the data in the table to that in the database to ensure that it is being queried correctly.
    - [ ] check
8. For the gender breakdown, check to see if the % Male is being calculated properly by looking at the data that's in the table.
    - [ ] check
9. For one of the data entry completeness breakdowns, compare the data in the table to that in the database to ensure that it is being queried correctly.
    - [ ] check
10. For one of the data entry completeness breakdowns, check to see if the % complete is being calculated properly by looking at the data that is in the table.
    - [ ] check

###<a name="stats_behav"></a> Behavioural Statistics
11. Click on the Behavioural Statistics tab. Try using the project filter Data Entry Statistics table. Does it work? Does it change what appears in the top table only (perhaps it should be made clearer that it only applies to the top table)?
    - [ ] check
12. For both tables, check that the % Completion makes sense in relation to the values in the table.
    - [ ] check
13. For both tables, check that the data in the table matches what is stored in the database.
    - [ ] check
14. Check that the "Please click here" links work in the Data Entry Statistics table.
    - [ ] check
15. After following this link, check that the incomplete candidates are correct in comparison to the incomplete forms in the database.
    - [ ] check
16. In the incomplete forms table, check that the candidate links take you to the appropriate candidate instrument forms.
    - [ ] check
17. Returning to the behavioural statistics page, check that the "Click here for breakdown per participant" link below the Data Entry Statistics table works.
    - [ ] check
18. Verify that this link takes you to page with completion statistics for all sites
    - [ ] check
19. Returning to the behaviouarl statistics page, check that the "Please click here" links work in the Double Data Entry Statistics table
    - [ ] check
20. After following this link, check that the candidates requiring double data entry are correct in comparison to the forms requiring double data entry in the database.
    - [ ] check
21. On the incomplete double data entry page, check that the candidate links take you to the appropriate data entry page for that candidate
    - [ ] check
22. Returning to the behavioral statistics tab, check that the "Click here for breakdown per participant for" link below the Double Data Entry Statistics table works.
    - [ ] check
23. Verify that this link takes you to page with double data entry statistics for all sites
    - [ ] check
24. Returning to the behavioural statistics page, verify that if you do not have the access_all_profiles permission you should not be able to click through to forms for candidates from other sites.
    - [ ] check
25. Check the the breadcrumbs from Completion stats page back to BVL stats tab within Statistics appear and allow you to use the "back" button to previous pages (future feature).
    - [ ] check

###<a name="stats_rel"></a> Reliability Statistics
26. Click on the Reliability Statistics tab. Try using the reliability filter. Check that you can filter by site and by projects, separately.
    - [ ] check
27. For one of the reliability modules, check that the data in each column makes sense in comparison to data in the database.
    - [ ] check
28. There should only be one reliability table on this page right?
    - [ ] check

###<a name="stats_mri"></a> MRI Statistics
29. Click on the MRI statistics tab. Try using the filter query. Filter by site and by project separately to ensure they are both working.
    - [ ] check
30. Look at the first table on this page (the first row is 'Complete' in MRI parameter form). Do the numbers in each cell match what is in the database. Should these columns have headers?
    - [ ] check
31. Looking at the MRI integrity statistics, do the numbers in the table make sense in comparison to what's stored in the database?
    - [ ] check
32. Try following the "Click Here for breakdown per participant" links. Do they take you to the appropriate page?
    - [ ] check
33. On the breakdown page you just loaded, are the incomplete candidates listed correct in comparison to what's listed as incomplete in the database?
    - [ ] check
34. Try clicking on one of the incomplete candidate links. Does it take you to the correct page in the imaging browser?
    - [ ] check
35. Returning to the main MRI statistics page, try using the scan breakdown filter. Filter by each type of scan. Does it work?
    - [ ] check
36. For one of the scan breakdowns, does the information in the table make sense in comparison to what is in the database? Does the % complete appear to be being calculated correctly.
    - [ ] check
37. Does the grand total row make sense with the data that is listed in the table?
    - [ ] check

## <a name="survey"></a>Survey Module Test Plan

1.  Check user permission : Survey Participant Management
    - [ ] check
2.  Selection Filter:  try filtering by PSCID, DCCID, Visit, and Instrument, ensure
    - [ ] check
3.  Enter a PSCID, email, visit label and Instrument then use “Clear Form” : should show visit and instrument “All” and blank for PSCID and email
    - [ ] check
4.  Ensure all columns are sortable (ascending and descendin.
    - [ ] check
5.  Click on a URL fill out field, make sure “Save and Continue” works (if mandatory fields are not filled out make sure it doesn’t allow you to save.
    Make sure that if you don’t fill out a field that is required, and you hit save and continue fields you have filled out are not erased.
    - [ ] check
6.  Add Survey button:
    - [ ] a. Try sending the URL to yourself -  make sure that both email addresses match in order for the “Email Survey” button to work
      (try mismatched email addresses to make sure you get an error message if they do not match.
    - [ ] b. Once you hit “Email Survey” you should get a blank page where you can customize an email to go along with the URL enter in a message and make
      sure it sends (also try the cancel button on this page). The email can be pre-populated for each instrument using participant_emails table.
    - [ ] c. Ensure that the instrument being sent is what you get (and that the URL brings you to the correct survey).
    - [ ] d. Use the `Create Survey` button (no email address should be specified).
    - [ ] e. Use the `Email survey` button by specifying email address.
    - [ ] e. Try mismatched PSCID and DCCID and should get an error message.
    - [ ] f. Try creating duplicate instrument for a candidate for a visit, should get an error message.
    - [ ] g. Try creating instrument for a candidate in a non-existing visit, should get an error message.
7.  Enable a new instrument for Survey module and verify survey can be created. (IsDirectEntry set to 1 in test_names table).
    - [ ] check
8.  Verify Status column in the module updates appropriately
    - [ ] a. When survey is created Status should be set to `Created` when no email address is specified
      and should be set to `Sent` if email address is specified
    - [ ] b. Status should be set to `In Progress` once the URL is accessed by user (or tester)
    - [ ] c. Status should be set to `Complete` once the survey is completed by clicking on Submit Data button on the review page.
9.  Verify instrument is marked as `Complete` and Administration is set to `All` after step 8.c
    - [ ] check
10. Test all functionality on multiple browsers ( Chrome and Firefox minimum).
    - [ ] check 

##<a name="timepoint_list"></a>Timepoint_list Test PLan

1. Access a candidate and ensure correct visits shown and links point to
   correct place.
    - [ ] check
2. Ensure that (access_all_profiles permissions is required) OR (data_entry permissions is required if user and candidate are the same site)
    - [ ] check
3. Ensure create timepoint link points to correct place
    - [ ] check
4. Ensure edit_candidate_info link points to correct place
    - [ ] check


##<a name="training"></a>Training module Test Plan

1. Check for Training item in the Clinical menu.
 - [ ] a. If current user has 'training' permission, menu item should be there.
 - [ ] b. If current user does not have 'training' permission, menu item should not be there.
2. Check for Training permissions (called 'training'. in the user accounts section.
    - [ ] check
3. Does Training module load when clicking menu item?
    - [ ] check
4. On training page, tests are loaded to appropriate lists (certification completed or not completed..
    - [ ] check
5. Opening a test expands to full test view.
    - [ ] check
6. Click accept button and review training content, check that each type of content is display.
 - [ ] text/html content
 - [ ] pdf content
 - [ ] video content
 - [ ] quiz content
7. Quiz testing
 - [ ] a. Quiz section can be filled out and submitted
 - [ ] b. If user fails the quiz, should see pop-up to choose next action.
 - [ ] c. If user passes quiz, they see pop-up saying they arecertified.
8. Completion of certification grants permission to administer instrument - [ ] check on the Examiner page.
    - [ ] check
9. Adding more <CertificationInstruments> in the config.xml is required to appear in the training section,
    as instruments requiring certification. Verify that config.xml settings work as expected.
    - [ ] check
10. Adding new test: import SQL and copy pdf and mp4 files to project/data/training/ directory.
 - [ ] a. see module Readme for example SQL content to import for adding new training and quiz.
 - [ ] b. media files (pdf, mp4. must have the same name as the test_name in order to display.
    Verify that this requirement works as expected.
    
##<a name="user_account"></a>User Account module Test plan

1. Make sure you do not have access to the User Account page if you do not have at least one of these permissions:
      - [ ] There can be only one Highlander.
      - [ ] User management / Survey module.
2. If you have access to the User Module, you should see all the users if you have permission 'Across all sites edit 
   create users'. Otherwise, only the users that belong to your site are shown.
    - [ ] check
3. Check that the Clear Form button works.
    - [ ] check
4. Search according to all criteria: site, user name, active, full name, pending approval, email and examiner. 
    - [ ] check
5. Check that if Site is set to 'All' in the filter, users that have a different site than the user logged in are 
   returned by the search (if any).
    - [ ] check
6. Try to add a user with a user name already taken: check that you can't.
    - [ ] check

###<a name="user_account_edit"></a>Edit User

7. Check that password rules are enforced.
    - [ ] check
8. Check that saving fails if you do not enter at least these informations:
      - [ ] User name.
      - [ ] Password (and confirm password).
      - [ ] First name.
      - [ ] Last name.
      - [ ] Email.
9. Check that if password and confirmed password do not match you get an error.
    - [ ] check
10. Check that if you do not enter an email address that is syntactically valid you get an error.
    - [ ] check
11. For an existing active user, edit the user's account and click 'Generate new password' and check 'Send email'.
    Save. Check that an email is sent to the user with the new password. Check that the password rules are enforced 
    for this new password. Check that after logging in, the user is immediately asked to update his/her password.
    - [ ] check
12. Check that if creating a new user an email is sent to him/her (requires email server). Also check that when a new
    user is logging in for the first time he/she is asked to change his/her password.
    - [ ] check
13. Check that if modifying a password for a user an email is sent to that user containing the new password (requires
    email server).
    - [ ] check
14. Check that when editing a user account it is not possible to set the password to its actual value (i.e. it needs to change).
    - [ ] check
15. Check that if the 'Display additional information' entry is set to false in the admin module, fields Degree,  
    Academic Position, Institution, Department, Street Address, City, State/Province, Zip/Postal Code, Country and 
    FAX are not shown.
    - [ ] check
16. Setting the Pending Approval for user X prevents user X from logging in until his/her account is approved.
    - [ ] check
17. Setting the Active=”No” for user X prevents user X from logging in until his/her account is active again.
18 Check that modifications made to the basic user infos are displayed when the user table is reloaded.
    - [ ] check
19. When editing an existing user: Check that Reset button restores previous settings (does not wipe all settings, or
    retain any changes).
    - [ ] check
20. When editing an existing user: Check that Back button takes you to the User Account page and does not save any 
    changes. 
    - [ ] check
21. When editing an existing user: Clicking on the 'User Account' breadcrumb takes you to the User Account page 
    without saving any changes to the user profile.
    - [ ] check

###<a name="user_account_pref"></a>My Preferences

22. Check that all users (even those with NO permissions) have access to the My Preferences page.
    - [ ] check
23. Change the user’s password.  Check that the password rules are enforced..
    - [ ] check
24. Check that if password and confirmed password do not match you get an error.
    - [ ] check
25. Check that saving fails if any field is left blank. 
    - [ ] check
26. Check that if you do not enter an email address that is syntactically valid you get an error.
    - [ ] check
27. Modify any field on the page and save, and go to the User Account page. Check that the modifications are 
    displayed when looking at the modified user account.  
    - [ ] check
28. Set the 'Receive doc repo notifications' to No. Upload a new document (any). Check that no email is sent to the 
    user.
    - [ ] check
29. Set the 'Receive doc repo notifications' to Yes. Upload a new document (any). Check that an email is sent to the
    user (requires email server).
    - [ ] check
30. Clicking on the 'User Account' breadcrumb takes you to the User Account page without saving any changes. If you 
    do not have access to the user account module, the system should tell you so.
    - [ ] check

###<a name="user_account_pass"></a> Reset Password

1. Change your password expiry in the backend so that it is a date in the past.
    - [ ] check
2. Login to LORIS. You should see an update password page.
    - [ ] check
3. Try out different passwords. When you type a password that is not in accordance with the listed rules, you should get an error notice:
   - [ ] The password must be at least 8 characters long
   - [ ] The password must contain at least 1 letter, 1 number and 1 character from !@#$%^&*()
   - [ ] The password and the user name must not be the same
   - [ ] The password and the email address must not be the same.
4. Try entering unmatched passwords. You should get an error notice.
    - [ ] check
5. Try entering the same password that you currently have. You should get an error notice.
    - [ ] check
5. Create a new password which complies with the rules and submit. Logout. Try logging back in with new password to see if it works.
    - [ ] check

###<a name="user_account_req"></a>Request account feature - Test Plan 
*Stored under User Accounts module test/ directory*
 
####<a name="user_account_req_form"></a> Request Account form: 
1. Verify that form returns error message for each field left blank
    - [ ] check
2. Verify that form returns appropriate error message for each field with invalid value entered (e.g. name < 3 chars, invalid email)
    - [ ] check
3. Verify that verification code is enforced (must match exactly)
    - [ ] check
4. Verify that new verification code loads on every refresh of the page
    - [ ] check
5. Verify that clicking "Submit" button with valid form data will load page acknowledging receipt (Thank you page)
    - [ ] check
6. Thank-you Receipt-acknowledgement page:  test "Return to Loris login page" button
    - [ ] check
	
####<a name="user_account_req_approve"></a>Approving new User Account Request:
7. Log in as another user who has permission:user_accounts and does Not have permission:user_accounts_multisite.  Verify that new account request notification is counted in Dashboard (count has incremented).
    - [ ] check
8. Verify that Dashboard "Accounts pending approval" link will load the User Accounts module filtered for all accounts where Pending(=1/Yes) and Site is not yet assigned
    - [ ] check
9. Approve a new user account request (set Pending=No, set Site, check "Notify" and "Generate new password" boxes, set various permissions).  
    - [ ] check
10. Verify that new user is notified by email when account is approved.
    - [ ] check
11. Once account is approved, try logging in with new user credentials
    - [ ] check

###<a name="user_account_lost"></a> Lost Password Test Plan

1. On the LORIS login page, click the "Forgot your password?" link and ensure you are taken to the lost password form.
    - [ ] check
2. Type a username that's not in use into the form and click "Submit". A warning should appear notifying the user that the name does not exist.
    - [ ] check
3. Enter your username in the form, or a username with your email attached to it. Click the submit button. A notice should come up saying that an email was sent.
    - [ ] check
4. Click the "Return to login screen".
    - [ ] check
5. Enter your username and the password emailed to you. Ensure that you can login with this password. You should be prompted to change your password upon successful login.
    - [ ] check
6. Change your password upon the prompt and log out again.
    - [ ] check
7. Try logging back in with your new password.
    - [ ] check