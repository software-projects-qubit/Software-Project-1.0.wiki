We have a switch case statement which performs a certain action based on the ACTION attribute stored in $choice. 

# POST ACTIVITY
If the $choice == POST_ACTIVITY, then this section of the switch case statement will be executed. We get the SRC_MEMBER_USER, which is the SRC member username which is stored in $member_username. We also get the ACTIVITY_TITLE from the app interface with the SRC_MEMBER interacting with it, this is stored in $activity_title. We then store the description of the ACTIVITY at $activity_desc. We finally get the ACTIVITY_DATE and ACTiVITY_TIME which are stored in $activity_date and $activity_time respectively. We have $stmnt which binds everything together along with the insert statement, we have the $args array taking all the attributes which are then executed by the database manager

# READ ACTIVITY
If the $choice == READ_ALL_ACTIVITIES, then we execute this part of the switch case statement. in $stmt we store the select * from ACTIVITY_TABLE which has ORDER BY since we want to order by the ACTIVITY_TIME AND ACTIVITY_DATE to rank them from newest to oldest on the list. Database manager executes all of these.

# UPDATE ACTIVITY
If the $choice == UPDATE_ACTIVITY, then we execute this part of the switch case statement. We get the ACTIVITY_ID which will be stored in the $activity_id attribute, the ACTIVITY_TITLE stored in the $activity_title and finally the ACTIVITY_DESC which is stored in the $activity_desc. The ACTIVITY_TITLE is the the "Heading" and the ACTIVITY_DESC is the description, the body content of the post explaining in further what the title meant. the $args array again takes these and stores them which are executed by the database manager.

# DELETE ACTIVITY
If the $choice == DELETE_ACTIVITY, then we execute this part of the switch case statement. We need the ACTIVITY_ID which is not known to us since it's auto incremented. We get this ID by allowing the SRC_MEMBER to click on it, which will return it. We store that in $activity_id which is then used in the $deleteCommentstmt. It is used to reference the exact comment. This action can be done by the SRC member or student, but neither can delete the other's contents. We can delete the ACTIVITY using the $activity_id value which will be removed from the table. We use $stmt to bind everything which is then executed by the database manager.
