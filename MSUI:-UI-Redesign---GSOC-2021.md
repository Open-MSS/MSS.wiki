# MSUI UI Redesign

**Student**: Aravind Murali

**Organization**: Python Software Foundation

**Sub-Organization**: Mission Support System

**Mentors**: Jörn Ungermann, Reimar Bauer, May Bär, Tanish Grover

**Useful Links**:
* [Proposal](https://docs.google.com/document/d/10A-1ZDOM4sBLN6OyRzVaZfct8NaLXO-1BFl6C1fYsCU/edit?usp=sharing)
* [GSoC Project Page](https://summerofcode.withgoogle.com/projects/#5204720941006848)
* [PSF Weekly Blogs](https://blogs.python-gsoc.org/en/aravindm711s-blog/)

## Project Details

My GSoC Project can be divided into two projects:


### Combined User Interface for MSUI and MSColab

![New Main Window](https://i.imgur.com/19rx68f.png)


Designed and developed a new User Interface (UI) which integrates two separate UIs, namely, MSUI and MSColab. Previously, the Main window (MSUI) was used to work locally, whereas, the MSColab window was used to work collaboratively. Since both the windows offer the same set of core functionalities to the user, having to switch between windows while working on a project becomes cumbersome. In the new UI, related functionalites have been grouped together and moved accordingly, making it convenient for the user.

#### New Profile Window

![New Profile Window](https://i.imgur.com/QEa5esG.png)


Developed a new profile window for the MSColab users. This window displays the users information like username and more, and also includes an option to delete the account. The users can also set their profile picture through gravatar.

### Configuration Editor

![New Configuration Editor](https://i.imgur.com/O8Jy7Uw.png)


Designed and developed a new configuration editor based on Qt-json-view, a python library. Previously, the config editor used to be a plain-text editor which requires the user to have prior knowledge of the JSON syntax. The new config editor removes this pre-requisite by providing basic editing options in a more intuitive way. It can also interactively notify the user if there are any invalid values in the configuration. The new editor also supports importing external configuration files, which it smartly merges with existing configuration.

## Development

The following are the list of Pull Requests have been successfully merged with [GSOC2021-AravindMurali](https://github.com/Open-MSS/MSS/tree/GSOC2021-AravindMurali) branch in the base repository.

| Pull Request Contents                                                                                                                                                               | Links                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| <ul><li>Implemented new connect window to allow user to login/add user, and also handles server authentication</li><li>Merged functionalities of MSUI and MSColab</li></ul>         | https://github.com/Open-MSS/MSS/pull/1030 |
| <ul><li>Modified behaviour of views while switching flighttracks</li><li>Refactored plugin implementation to be able to use, out of the box, with open/save/import/export</li></ul> | https://github.com/Open-MSS/MSS/pull/1059 |
| <ul><li>Added plugin support for "add project" feature of MSColab</li><li>Refactored tests related to MSUI and MSColab windows</li></ul>                                            | https://github.com/Open-MSS/MSS/pull/1079 |
| <ul><li>Implemented new profile window, with gravatar support</li></ul>                                                                                                             | https://github.com/Open-MSS/MSS/pull/1086 |
| <ul><li>Initial implementation of the new configuration editor</li></ul>                                                                                                            | https://github.com/Open-MSS/MSS/pull/1103 |
| <ul><li>Added validations for options in the configuration editor</li></ul>                                                                                                         | https://github.com/Open-MSS/MSS/pull/1154 |
| <ul><li>Refactored implementation of config loading process</li></ul>                                                                                                               | https://github.com/Open-MSS/MSS/pull/1159 |
| <ul><li>Updated Help window for MSColab</li></ul>                                                                                                                                   | https://github.com/Open-MSS/MSS/pull/1161 |

* Note: All the tests related to my project have been added/refactored for the new UI.

## Final Project Outcome

**Considering the scope of my project, all the goals have been met.**

* MSUI UI Redesign
    * MSColab interface is integrated with the main window to provide easy access between local flighttracks and shared projects.
    * MSColab project options like User management, Chat, Version history is moved to the menubar in order to decongest the user interface.
    * Separate window for Connecting/LoggingIn/Registering to MSColab. This window also takes care of HTTP Server authentication.
    * Profile window to display user details and providing user-related options.
* Configuration Editor
    * More user-friendly way to edit the configuration options.
    * Invalid configuration options will not be accepted/stored.
    * Only the non-default values will be stored in mss_settings.json.
    * Supports importing external configuration files, which will be smartly merged with the existing configuration.
    * Supports exporting valid configuration as a JSON file. (Note: Exported configuration file will only contain non-default values)

## Future Scope

Some suggestions to further improve the tool would be:
* Implement stricter validity checks on configuration options, in the new editor.
* Extend UI functionality in the new editor, for better user-experience. For example, provision for moving an option up/down a row.

## Acknowledgements

I would like to thank my mentors - Jörn, Reimar, May and Tanish for their continuous support throughout my project. The communication was clear and the suggestions/feedback that I got from my mentors were incredibly helpful.

Working with an international team helped me gain a lot of exposure. And, also learnt about a new work culture.

I would also like to thank the PSF organization and the GSoC team for providing such a great opportunity to contribute to open source.