# Welcome to the Mail Behaviours plugin wiki!

Beware that it is still under construction, please stay tuned...

## Introduction
Let's talk about some scenarii: 
* You are Donald Trailblazer IT technician (email: donald.trailblazer@mail.local), working on laptop issues.
* One of your users is Alice Kramden (email: alice.kramden@mail.local).

### Scenario: Ticket creation:
* Alice knows you and such she sends an email directly to you instead of using the GLPI email account (glpi@mail.local).
* So from here, as IT technician, you have three possibilities:
1. You can manually create a ticket, set the requester, and then copy/paste the content of Alice's email.
1. Or you can forward the email to GLPI, wait for ticket creation, and then you can change the requester from you (by default GLPI set the email sender as the requester) to Alice
1. Or you can forward the email to GLPI using the [[On Behalf feature]] of this plugin, so that the ticket will be created as if Alice had sent it directly to GLPI: she will be the requester, and you will be the creator (writer) of the newly created ticket.

### Scenario: Followup creation:
* Alice has created a ticket and she received a notification email from GLPI to inform her that her ticket has been in charge by you (Donald Trailblazer).
* Alice knows you and such she forwards this GLPI notification to you adding some valuable information about her issue (instead of answering to GLPI email account (glpi@mail.local)).
* So from here, as IT technician, you have three possibilities:
1. You can manually create a followup into the ticket, and then copy/paste the content of Alice's email. But in this case the followup creator will be you and not Alice.
1. Or you can forward the email to GLPI, it will create a new followup into the ticket (as the email subject contains the ticket number). But in this case the followup creator will be you (by default GLPI set the email sender as the followup writer/creator) and not Alice.
1. Or you can forward the email to GLPI using the [[On Behalf feature]] of this plugin, so that the followup will be created into the ticket as if Alice had sent it directly to GLPI: she will be the creator of the followup.

### Scenario: add watcher:
You may need to create tickets with watchers (users and/or groups), for that you may use the "Add watcher" feature, see below the [[Add watcher feature]] section. This feature enables you to add as many watcher as you want (users and/or groups). Of course GLPI may by default add all the users in CC of the email. But this is limited to users, and the drawback is that these users will receive the initial emails. With the [[Add watcher feature]], the users will not by carbon copy of the initial email, but will only be added as watchers in the ticket (if notifications to watchers are enabled, then they may receive a GLPI notification).

## Content

1. [[On Behalf feature]]
1. [[Add watcher feature]]
1. [[Regular Expression]]

Regards,
Tomolimo