
![image](https://github.com/user-attachments/assets/a3800ee5-4ea7-46aa-860f-325ed76cea34)

# Google Summer of Code' 24 Final Report
* Name - Rohit Prasad ([@rohit2p](https://github.com/rohit2p))
* Organisation - [Python Software Foundation](https://www.python.org/psf/)
* Sub-Organisation - [MSS](https://github.com/Open-MSS)
* Mentors - [Joern Ungermann](https://github.com/joernu76), [Reimar Bauer](https://github.com/ReimarBauer) and [Matthias Riße](https://github.com/matrss)
* Project - [Mission Support System: Improve multiple flightpath docking widget](https://summerofcode.withgoogle.com/programs/2024/projects/etUuDPva)
* Project Branch - [GSOC2024-RohitPrasad](https://github.com/Open-MSS/MSS/tree/GSOC2024-RohitPrasad)
* You can checkout my weekly [blogs](https://social.python-gsoc.org/@Rohit) on Mastodon and my complete [proposal](https://docs.google.com/document/d/1-uEnEgYV0VA1ZybVwoiTTNGhQct-lpG0c4VTXzu34Es/edit?usp=sharing)!

## Project Goal

The primary goal of this project was to enhance the functionality and user experience of the Multiple Flightpath Docking Widget within the Mission Support System (MSS). This widget is responsible for displaying multiple flight tracks simultaneously, but it lacked several key features that could improve its usability and efficiency. Throughout the project, I focused on adding and refining various features to make the docking widget more powerful and user-friendly. Additionally, I contributed to improving some functionalities within the SideView and TopView Option Widgets.

## Features Implemented 
## Feature 1: Flight Track Line Customization in Option widget of Side View and Top View

This feature enhances both the Side View and Top View Option Widgets by introducing customization options for flight track line visualization. Users can now modify the appearance of flight tracks line through several new controls:

* **Line Thickness:** This allows users to adjust the thickness of the flight track lines. The default thickness is set to 2.00, but users can increase or decrease it as needed.

* **Line Style:** A dropdown menu has been added to let users select between different line styles, including dashed, dotted, and dash-dot patterns. By default, the line style is set to solid, but it changes according to the user's selection, allowing how flight paths are displayed.

* **Line Transparency:** Users can now adjust the transparency of flight track lines, with the default value set to 100% opacity. This feature allows for better visualization, especially when multiple flight tracks overlap.

Additionally, QSettings is used to store and restore the user’s preferences. This ensures that after the window is closed and reopened, the selected line thickness, style, and transparency are retained, providing a more seamless user experience.

![image](https://github.com/user-attachments/assets/8b647c82-c9a9-4b4d-b508-4dcee97449f1)
![image](https://github.com/user-attachments/assets/42d8d0c2-9be2-4055-b6de-dce909842edd)


### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2407
* https://github.com/Open-MSS/MSS/pull/2471 (tests)

***
## Feature 2: Custom Color Palette

I introduced a new custom color palette to improve the user experience when selecting colors for flight tracks, etc. Previously, the MSS application relied on the default PyQt color picker, which provided a wide range of colors but lacked distinct and easily distinguishable options. Many of the colors were too similar, making it difficult to differentiate between multiple flight paths.

The new custom color palette addresses this issue by offering a set of distinct, visually separated colors. In addition to improving functionality, the color picker now features a more minimalist and modern design, enhancing the overall aesthetics of the application. This is implemented in different widgets such as option widget of Topview and sideview also in multiple flightpath docking widget.

![image](https://github.com/user-attachments/assets/c4349f43-6e75-4e0c-8a07-6fa59b41c7f5)

### Pull Requests:
https://github.com/Open-MSS/MSS/pull/2428

***


