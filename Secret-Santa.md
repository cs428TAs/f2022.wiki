## Proposal
PROPOSED BY: Nolan Barry

This would be a (responsive/mobile-first) website that families/friend groups/etc. could use to play a game of Secret Santa without one person knowing everything. The "host" would create a game and send invite links to everyone who could create a passwordless account with their phone number/email. Once everyone has joined, the host would start the game, and Secret Santa would automatically make assignments and send texts/emails to everyone who is playing.

There is some extra work to be done on the basic design (not everyone in a family necessarily has a phone or email address), but I think it does solve the problem that almost every game of Secret Santa I've played has eventually been spoiled.

## Members:
* Nolan Barry
* Tammy Farnsworth
* Alexis Alvarez
* Ameilya Monson
* Jared Curtis

Architect: Nolan Barry  
Project Manager: Alexis Alvarez

#### Suggested Features
* Games are hosted by a single person
* Games have randomly generated add codes other users can use to join the game
* Users can join using a OTP with an email/phone
* Multiple accounts can be connected to one email/phone to allow parents to add their children
* When host chooses to start game, secret santa assignments are made and texts/emails are sent to the appropriate users
* Hosts can set rules for secret santa assignments (not let one player be assigned another specific player) 
* Players in a game can create wishlists or lists of interests
* Secret Santas can anonymously message their assigned gift recipient
* A single account can be in more than one game simultaneously
* Host has the option to manually assign some or all secret santas
* Host has option to change phone numbers/emails for account recovery
* Players get notifications if their gift recipients update their wish list
* Host can set and change the date and time of the gift exchange
* Date of exchange is visible to all players
* Notifications/Reminders get sent out to all players as the date of the gift exchange gets close

### Org Chart

[CS428 Org Chart.pdf](https://github.com/cs428TAs/f2022/files/9602613/CS428.Org.Chart.pdf)

### Roles and Responsibilities
Chief Architect
* Design front and back end communication
* Decide on technology to be used for project
* Ensure software is consistent for whole project

Project Manager
* Collect information and turn in status report each week
* Coordinate creation of weekly deliverables
* Make sure project is on track and assign tasks

Front End Developer
* Design user friendly website for creation and management of secret santa games
* Create website to display information for secret santa games

Back End Developer
* Create database to store secret santa game and user information
* Create APIs to access database

Full Stack Developer
* Coordinate with both front and back end developers to ensure front and back end communicate correctly
* Assist front and back end on delayed tasks
