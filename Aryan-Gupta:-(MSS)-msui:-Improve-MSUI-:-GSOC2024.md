![GSoC 2021](https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-logo-horizontal-800.png)

# Google Summer of Code' 24 Final Report

- **Name** - Aryan Gupta ([@workaryangupta](https://github.com/workaryangupta))
- **Organisation** - [Python Software Foundation](https://www.python.org/psf/)
- **Sub-Organisation** - [MSS](https://github.com/Open-MSS)
- **Mentors** -  [Reimar Bauer](https://github.com/ReimarBauer) and [Matthias Riße](https://github.com/matrss)
- **Project** -  [Improve MSUI](https://summerofcode.withgoogle.com/programs/2024/projects/oqIslN07)
- **Project Branch** - [GSOC2024-AryanGupta](https://github.com/Open-MSS/MSS/tree/GSOC2024-AryanGupta)
- You can checkout my weekly [blogs](https://social.python-gsoc.org/@aryan) on Mastodon and my complete [proposal](https://docs.google.com/document/d/1ze1vrtJJtRoCmyCh5KegrJpK9E0DHYa6ll44NJ5M3OY/edit?usp=sharing)!

-----
## Project Goals

The primary goal of this project was to enhance the user interface of Mission Support System - MSUI. The focus was on implementing usability and functionality improvements to optimize user interactions and overall user experience.

-----
## Features Implemented

## Feature 1: Custom Profile Images (Merged)

The feature enhances MSColab by allowing users to upload custom profile images, replacing generic initials used during login and chat interactions. This update not only personalizes user accounts but also improves the visual interaction within the platform. By substituting text initial default profile image with personal images, the feature fosters a sense of individuality and enhances user engagement. It contributes significantly to the platform’s aesthetics and usability, making MSColab more engaging and visually appealing.

<img width="648" alt="Screenshot 2024-08-18 at 12 58 44 PM" src="https://github.com/user-attachments/assets/8a6f77ad-84e1-4497-9efd-391f204089fa">

### Code Highlights:
* Integrated binary data handling within the User model to store images initially.
* Transitioned to storing the relative paths of images in the database to improve efficiency.
* Implemented image upload functionality within the UI, allowing users to select and upload images from their system.
* Developed a centralized file management system to handle uploads, reducing redundancy and enhancing maintainability.

### Video Demonstration:
https://fz-juelich.sciebo.de/s/m8c6paLApNpK83W/download#.mp4

### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2405
* https://github.com/Open-MSS/MSS/pull/2436


-----

## Feature 2: Real-Time tracking of active users in an operation  (Merged)

Developed a real-time system to show how many users are actively working on the selected operation, promoting a more collaborative environment.

<img width="734" alt="Screenshot 2024-08-18 at 1 37 32 PM" src="https://github.com/user-attachments/assets/f3f957e7-d3ce-4e2b-8031-28cb6be070e8">

### Code Highlights:
* Implemented user tracking using Socket.IO, allowing real-time updates when users join or leave an operation.
* Developed UI component to display the active user count dynamically.

### Video Demonstration
* https://fz-juelich.sciebo.de/s/EseQWbwe40a9FLQ/download#.mp4

### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2437


-----

## Feature 3: Improve MSColab Chat

The goal was to enhance the existing chat system within MSColab by introducing the following enhancements -
* Create a separate channel for service messages to improve readability by preventing them from interfering with regular chat messages.
* Show user profile images alongside their names in the collaborator list.
* Overlay a green dot on active users' profile image in the collaborator list to visually indicate their current activity status.
* More detailed service messages: Service messages to specify what changes was made by a collaborator in the flight-track - "waypoint {num} moved", "deleted waypoint {num}", "inserted a new waypoint", "created hexagon", "deleted waypoints x-y".

<img width="1069" alt="Screenshot 2024-08-18 at 1 32 38 PM" src="https://github.com/user-attachments/assets/73f76c4f-0862-4603-a693-604585f65722">

### Video Demonstration
* https://fz-juelich.sciebo.de/s/OxQl62jqqbslbRm/download#.mp4

### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2453

-----


## Acknowledgements

I would like to sincerely thank my mentors, **Reimar Bauer** and **Matthias Riße**, for their constant support and guidance throughout the program. Their patience in addressing even my smallest doubts, along with their help in teaching me some industry level coding practices to write good and efficient code, have been invaluable to my growth.

I would also like to express my gratitude to **Google** and the **Python Software Foundation** for giving me the opportunity to participate in this incredible program.



