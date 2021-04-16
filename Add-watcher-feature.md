## How to use the Add watcher feature

This feature can be used to add watchers during Ticket creation. This is not link to the "On Behalf" feature, and it can be used at any times when sending an email to GLPI (it is only active for a ticket creation).
  
This feature enables you to add as many watcher as you want (users and/or groups). Of course GLPI may by default add all the users in CC of the email. But this is limited to users, and the drawback is that these users will receive the initial emails. With the Add watcher feature, the users will not by carbon copy of the initial email, but will only be added as watchers in the ticket (if notifications to watchers are enabled, then they may receive a GLPI notification).

[[images/add-watchers email.png]]

In this example, the plugin will add the following users: Donald Trailblazer and My Manager (the user in GLPI with this name) in the watcher list of the ticket, and the plugin will add the group with the name "itgroup" in the watcher list.




