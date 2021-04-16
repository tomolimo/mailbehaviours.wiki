## How to use the On Behalf feature

This feature can be used for ticket creation and for Followups creation (see note at bottom of this page).  

**Note**: When forwarding an email to GLPI in order to create a followup in an existing ticket, the email subject must be like the one sent by GLPI with an email notification like: _[GLPI #0426597] Update of a ticket - My laptop is out-of order_.

If you (as Donald Trailblazer) receive an email and want to forward it to GLPI, and you want that the initial sender of the email to be the requester of the ticket.
1. Initial received email:  
[[images/initial email.png]]
1. Forward the initial email to glpi. Don't forget to add ## in front of the "From" like shown below:
[[images/forward email.png]]
1. That's it, the ticket will be created "On Behalf" of Alice:
[[images/created ticket.png]]

