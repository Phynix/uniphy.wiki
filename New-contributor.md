# How to start #

## Means of communication ##
### E-Mail ###

Request your personal e-mail redirection from first_name.surname@phynix.science.  
Therefore, send an e-mail to info@phynix.science with the following things:  
  - your first name and surname
  - a valid e-mail address to receive project related mails

Any e-mail sent to first_name.surname@phynix.science will then be redirected to your e-mail address.

### Slack  ###

Slack is an extended chatroom used in Phynix for communication. An invitation will be sent to you with the creation of your e-mail redirection or you can directly [use your @phynix.science address to login.][phynix-slack]
 
The chat room's name is: _science-phynix_  
located at: [_science-phynix.slack.com_][phynix-slack]
There is an app available, both for smartphones as well as for [Desktops][slack-desktop-download].

### Forum ###

There will be a forum available for extended discussions about anything of the package.

### Github issues and project management ###

To keep track of the issues and their status as well as milestones, projects and ongoing work, we use [ZenHub][ZenHub-link]. It is a lightweight Chrome/Firefox extension which adds an additional "Boards" and "Reports" next to "Pull requests" directly on the github-site. The meaning is as follows:

  - _New Issues_: The place for newly created issues. Place to decide what should happen to the issue (wontfix, icebox, work on it etc.)
  - _Icebox_: Freezed issus and improvements; thins that will probably be worked on, but anytime later.
  - _Backlog_: The collection of issues that should be worked on.
  - _Planing_: Before any code is written, the fix/improvement and its implementation should be planned and discussed to fit into the library.
  - _In Progress_: The issues developers currently work on.
  - _Review/QA_: If a fix/improvement has been implemented, it will be reviewed by (core-)developers to ensure high code quality.
  - _Closed_: Once the review is done and automatic tests have accomplished, the contribution will be merged into the developer-branch.

## Developer guidelines ##

### Git-flow ###

Phynix uses the advanced git-flow feature for its development. The basic structure consists of the following branches:

  - _Master_: The stable branch containing all releases. This is the branch users should look at and download (via PIP). Features in this branch are complete and work flawless. Documentation as well as examples are available.
  - _Develop_: The develop branch is a stable branch. Everybody should be able to fork from it at any time without facing bugs. Compared to the _Master_, features and implementations can be partial (but working!). Merging into _Develop_ is the point of the workflow where your contribution will be reviewed critically, so be prepared for your code to be rejected until it fulfills the project standards.
  - _Feature_: Any other branch name like "feature", "issue" or your personal (descriptive) favorite name, are intended to be worked on. Those branches are unstable, buggy and incomplete.

### Style-guide and conventions ###

To make sure we all write code consistently, please read the small guidelines before starting to contribute.
TODO: add guidelines in Wiki

### Internal package structure ###

In order to understand the why and where of the package, read the following guide to make your contributions consistent and acceptable. Also make sure to properly document the ideas, traps and dependencies of your contributions later on in the wiki.
TODO: add internal package structure wiki


[ZenHub-link]: https://www.zenhub.com/
[phynix-slack]: https://phynix-science.slack.com
[slack-desktop-downlaod]: https://slack.com/downloads/