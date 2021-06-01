# MVP List

[WIP]

Dungeon and Dragons Group Finder is a website for finding groups to play DnD with.

## 1. New Account creation, log in, log out, and demo login

* Users can sign up, log in, and log out through a navbar.
* Users can use a demo log in to try the site.
* Logging in and out should keep the user on the same page.
* Auth should be persistent 

## 2. Groups

* Logged in users can host game jams.
* Logged in users can update and delete their own game jams.
* All Users can view upcoming game jams in a well formatted manner.
* All users can view a game jam info page.
* Bonus - All users can search game jams by search terms, date, tags, etc.

## 3. events

* Logged in users can create teams as a team admin.
* Logged in users can apply to teams on the team info page.
* Team admins can manage the team roster.
* Team admins can manage team dashboard page.
* Team admins can set the team as participating in a game jam.
* Team admins can set the team as looking for new members, as well as new member criteria.
* Team admins can accept, reject, or remove team members.
* Team members can leave a team.
* All users can view open teams in a well formatted manner.
* Bonus - Open teams can be filtered by game jam.
* Bonus - All users can search open teams by search terms, skillsets, tags, etc.






***


# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the signup form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the homepage to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## GameJams

### Hosting a GameJam

* As a logged in and authorized user, I want to be able to host a game jam.
  *  When I'm on the GameJam creation page:
     * I would like to be able to fill out the title, themes, description, startDate, duration, and location.
     * I would like to be able to see the GameJam's page as soon as I submit.

### Editing a GameJam event

* As a logged in and authorized GameJam host, I want to edit the GameJam information and moderate teams and team generated content.
     * I would like an edit button on various sections of the GameJam's page allowing me to edit the information in that section.
       * In case teams or other users post content that is inappropriate or breaks the rules, I would like to be able to delete said content.
       * In case teams or other users break the rules or otherwise need to be disassociated with the GameJam, I would like to be able to remove teams or users from the GameJam's team roster.

### Deleting a GameJam event

* As a logged in and authorized host, I want be able to delete a GameJam event in case it needs to be cancelled or it has ended.


## Teams

### Team Creation

* As a logged in and authorized team captain, I want to be able to create a team and submit to GameJams.
  *  When I'm on the team creation page:
     * I would like to be able to name my team.
     * I would like to be able to find potential team members.
     * I would like to be able to add team members
     * I would like to be able to add additional information about my team such as a short blurb about the team or its mission.

### Team Management

* As a logged in and authorized team captain, I want to be able to manage my team and enter/submit to GameJams
  *  When I'm on the team dashboard:
     * I would like to be able to edit my team name and information
     * I would like to be able to find potential team members.
     * I would like to be able to add team members.
     * I would like to be able to give other team members captain privileges.
     * I would like to be able to kick team members from the team.
     * I would like to be able to assign team members tasks and due dates.
     * I would like the team's games and information to be displayed on the team's public page.
     * I would like to be able to disband the team and delete the team's page.
  *  When I'm on a GameJam's page:
     * I would like to be able to enter as a GameJam team.
     * I would like to be able to submit our game to to the GameJam.
     * I would like to be able to withdraw from a GameJam


## Individual Users

### Profile Management

* As a logged in and authorized user, I would like to edit and manage my profile.
  * On the home page:
    * I would like to be able to browse and search games.
    * I would like to be able to browse and search teams.
    * I would like to be able to browse and search GameJams.
  * On my profile page:
    * I would like to be able to edit my personal information.
    * I would like to be able to edit my stated skillset.
    * I would like a list of the teams I'm on.
    * I would like a list of GameJams I'm entered in.
    * I would like a list of the games I've worked to be displayed on my public page.
  * On the team's page:
    * I would like to be able to request to be on the team.
    * Once on the team, I would like to be able to leave the team if necessary.
  * On the GameJam's page:
    * I would like to be able to browse and search for teams looking for members.




