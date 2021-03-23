This repo is forked from neu-se/covey.town and aims to add the functionality of privates spaces in the towns.

## Problem Statement
Our proposal aims to solve the problem of maintaining communications between presenters and their audience. We seek to address issues by creating private spaces where communication is always enabled for the host/presenter (rather than communications being enabled based on proximity.) These spaces would permit control over the space to the presenter, such as the ability to present or the ability to remove distractions from inside the private space. Example uses for this feature are private meetings, classes, and presentations.

We are interested in developing this feature because with the current functionality of Covey.Town, it is a hassle to assemble in a confined spot, and we think that a dedicated space that keeps communication consistent would help alleviate that. Furthermore, it may be frustrating to communicate locations that don’t have identifying landmarks, so by being able to specify an existing space, this functionality serves as a convening space for your group.

## User stories and acceptance criteria:
 
| # 	| User Story                                                                         	| Acceptance Criteria                                                                                                                                                                                                	|
|---	|------------------------------------------------------------------------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| 1 	| As a presenter, I want to host meetings with an audience.                          	|**My conditions of satisfaction are:** 1-) I can claim a space. 2-) The private space is easy to find 3-) My audience can access the space 4-) My audience can always see and hear me  5-) The audience can raise a hand to ask questions   	|
| 2 	| As a presenter, I want my presentations to be distraction-free.                    	| **My conditions of satisfaction are:** 1-) I can control who is allowed to speak. 2-) People are not running around outside the presentation space (or at least I can’t see them)                                               	|
| 3 	| As a presenter, I want to be able to manage access to a meeting (private meeting). 	| **My conditions of satisfaction are:** 1-) I can select the audience that can join my room (but don’t have to) 2-) I can remove people from the presentation space. 3-) Notify people on my whitelist which room I am presenting in 	|
| 4 	| As a presenter, I want to be able to control the flow of my presentation.          	| **My conditions of satisfaction are:** 1-) I can select who has permission to speak or share their screen within my private space 2-) I can give other people permission to host.                                               	|

## High-Level Architecture
![Architecture Diagram](https://i.imgur.com/1d3R54w.png)
### A backend meeting component that keeps track of:
* What meetings are occurring
* Who is hosting a particular private space
* Who is allowed to be in a particular private space
* Who is currently in a particular private space
 
### A frontend meeting component that interfaces with both twillio and backend meeting component to:
* Allow users to claim a private space
* Allow users to join a private space they are in a whitelisted in
* Only display users who are in the private space
* Only display user videos for users in a private space
* Prioritize the host (video + private space controls)

### Notes
* The backend will make use of a push architecture (observer pattern) to update frontend clients about space events (user joins, leaves, host change, etc…)
* The frontend will receive updates from the backend and update the state of the space based on the type of update
* For example, if a user joins a private space, allow that player to be rendered and video to be displayed. 
* If a user is not in a private space, do not display the user’s video or character in the private space.
* This architecture makes use of the Twilio Video API (already implemented in Covey.Town) and more specifically filters user videos based on who is in a private space.

## Work Breakdown
As a presenter, I want to host meetings with an audience.
* I can claim a space.
  * Provide logic for determining a space’s host and starting a meeting within the space.
* The space is easy to find
  * Bake in new locations on the map for use as spaces. (not user-created)
* My audience can access the space
  * Implement custom tiles/spaces that allow users to enter a meeting once they are walked on.
* My audience can always see and hear me 
  * Prioritize the video of the private space host.
* The audience can raise a hand to ask questions
  * Implement a front-end system to enable participants to raise their hands.

As a presenter, I want presentations to be distraction-free.
* I can control who is allowed to speak
  * Provide access controls to the host to kick/mute people.
* People are not running around outside the presentation space (or at least I can’t see them)
  * Don’t show people outside of the space.
* Consider allowing users outside of space to see inside (but not see video/audio).

As a presenter, I want to be able to manage access to a meeting (private meetings).
* I can select the audience that can join my room (but don’t have to)
  * Allow presenters to add users to a whitelist of those who can access the room.
  * Users not on the whitelist:
    * physically can’t enter the space
    * cannot connect to users that are in my space
    * cannot see or hear my video or voice
    * their avatars are grayed out or invisible to people inside the space to avoid distraction
* I can remove people from the presentation space.
  * Remove users from the whitelist and physically remove their characters from the space. (kick)
  * Prevent them from coming back even if there is no whitelist (blacklist/ban)
* Notify people on my whitelist which room I am presenting in
  * Set up a player notification system.

As a presenter, I want to be able to control the flow of my presentation.
* I can select who has permission to speak or share their screen within my private space
  * Implement meeting permissions.
* I can give other people permission to host.
  * Implement multiple hosts or co-host structure (presenter mode)
