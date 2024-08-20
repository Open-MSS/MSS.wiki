![GSoC 2021](https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-logo-horizontal-800.png)

# Google Summer of Code' 24 Final Report

- **Name** - Aryan Gupta ([@workaryangupta](https://github.com/workaryangupta))
- **Organisation** - [Python Software Foundation](https://www.python.org/psf/)
- **Sub-Organisation** - [MSS](https://github.com/Open-MSS)
- **Mentors** -  [Reimar Bauer](https://github.com/ReimarBauer) and [Matthias Riße](https://github.com/matrss)
- **Project** -  [Improve MSUI](https://summerofcode.withgoogle.com/programs/2024/projects/oqIslN07)
- You can checkout my weekly [blogs](https://social.python-gsoc.org/@aryan) on Mastodon and my complete [proposal](https://docs.google.com/document/d/1ze1vrtJJtRoCmyCh5KegrJpK9E0DHYa6ll44NJ5M3OY/edit?usp=sharing)!

-----
## Description

This project aims to significantly enhance the user interface of the Mission Support System - MSUI - by implementing a comprehensive set of usability and functionality improvements, tailored to streamline user interaction and optimize the overall user experience.

-----

## Feature 1: Custom Profile Images

The feature enhances MSColab by allowing users to upload custom profile images, replacing generic initials used during login and chat interactions. This update not only personalizes user accounts but also improves the visual interaction within the platform. By substituting text initial default profile image with personal images, the feature fosters a sense of individuality and enhances user engagement. It contributes significantly to the platform’s aesthetics and usability, making MSColab more engaging and visually appealing.

<img width="648" alt="Screenshot 2024-08-18 at 12 58 44 PM" src="https://github.com/user-attachments/assets/8a6f77ad-84e1-4497-9efd-391f204089fa">

### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2405
* https://github.com/Open-MSS/MSS/pull/2436


-----

## Feature 2: Real-Time tracking of active users in an operation

While working on an operation, a feature that helps to visualize the number of users simultaneously working on an operation in real-time allows users to quickly and easily see the level of collaboration happening on an operation at that given time.

<img width="734" alt="Screenshot 2024-08-18 at 1 37 32 PM" src="https://github.com/user-attachments/assets/f3f957e7-d3ce-4e2b-8031-28cb6be070e8">

### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2437


-----

## Feature 3: Improve MSColab Chat

The goal is to enhance the existing chat system within MSColab by introducing the following enhancements-
* Create a separate channel for service messages to improve readability by preventing them from interfering with regular chat messages.
* Show user profile images alongside their names in the collaborator list.
* Overlay a green dot on active users' profile image in the collaborator list to visually indicate their current activity status.
* More detailed service messages: Service messages to specify what changes was made by a collaborator in the flight-track - "waypoint {num} moved", "deleted waypoint {num}", "inserted a new waypoint", "created hexagon", "deleted waypoints x-y".

<img width="1069" alt="Screenshot 2024-08-18 at 1 32 38 PM" src="https://github.com/user-attachments/assets/73f76c4f-0862-4603-a693-604585f65722">

### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2453

-----


## Acknowledgements

I would like to sincerely thank my mentors, **Reimar Bauer** and **Matthias Ribe**, for their constant support and guidance throughout the program. Their patience in addressing even my smallest doubts, along with their help in teaching me some industry level coding practices to write good and efficient code, have been invaluable to my growth.

I would also like to express my gratitude to **Google** and the **Python Software Foundation** for giving me the opportunity to participate in this incredible program.



