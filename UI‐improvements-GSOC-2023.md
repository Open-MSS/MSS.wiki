![GSoC 2021](https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-logo-horizontal-800.png)

# Google Summer of Code' 23 Final Report

- **Name** - Shubh Gaur ([@sratslla](https://github.com/sratslla))
- **Organisation** - [Python Software Foundation](https://www.python.org/psf/)
- **Sub-Organisation** - [MSS](https://github.com/Open-MSS)
- **Project** -  [UI‐improvements](https://summerofcode.withgoogle.com/programs/2023/projects/Fwp7HUHy)
- **Proposal** - [View / Download](https://blogs.python-gsoc.org/media/proposals/Mission_Support_SystemMSS_ShubhGaur_2.pdf)

-----

## Project 1: Modernize fs_filepicker

### Summary:
The goal of this project is to enhance the user interface of the fs_filepicker, giving it a contemporary appearance and incorporating features to improve user-friendliness.

### Aim:
- To provide a modern look to the fs_filepicker.
- Migrate the folders to their own QTreeWidget and implement a tree-like view.
- Add buttons to go back and forward in the dir.
- Add new icons and their licences.
- Implement searching at the single level of dir.

### Tasks Achieved:
- PRs:
    - https://github.com/Open-MSS/fs_filepicker/pull/52
    - https://github.com/Open-MSS/fs_filepicker/pull/57

-----

## Project-2: View Layout and Restoring

### Summary:
The idea behind this project is to store the open windows as well as the state of the windows within MSColab such that they are regenerated upon switching to the project. These layouts are tedious to re-create after shutting down the application. The user is able to store the current operation layout(what views are open and at what position) and when we come back to the operation later these layouts can be retrieved.

#### Note:
After some discussion with [Joern](https://github.com/joernu76) the goals of the project were redefined. So there are some changes wrt to the project proposal.

### Aim:
- Store the operation in a JSON variable which would contain its name position, screen number, and all the children's object details.
- This JSON will be then sent to the new database table created called OperationLayout via the server.py and file_manager.py
- The JSON data can be recalled whenever we restart the application or in between operations.
- The retrieved data will be used to open views which is present in the JSON data and will be repositioned to their initial positions.

### Tasks Achieved:
- Now we are able to store all views that are open as well as their position so that they can be restored whenever we want.
- PRs:
    - https://github.com/Open-MSS/MSS/pull/1867
   
-----

***You can find a detailed description of progress and work done in [weekly blogs](https://blogs.python-gsoc.org/en/sratsllas-blog/).***

-----

## Future Work

I plan on contributing significantly to the project after the GSoC period. Things I plan to do:
- Further improving the code quality and working on making the codebase future-proof.
- Fix remaining bugs and future bugs if they happen.
- Improve the Storing Layout so that we can also retrieve the drop-down menu and button status.

-----

I am thankful to **Google**, **Python Software Foundation**, and **MSS** for providing me with this excellent opportunity and the mentors, [Reimar Bauer](https://github.com/ReimarBauer), [Joern Ungermann](https://github.com/joernu76), [Sonja Gisinger](https://github.com/gisi90), [Matthias Riße](https://github.com/matrss) and [Christian Rolf](https://github.com/crolf), who guided and helped me throughout the program.
