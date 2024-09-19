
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
* https://github.com/Open-MSS/MSS/pull/2428
* https://github.com/Open-MSS/MSS/pull/2471 (tests)

***
## Feature 3: Enhanced Flight Track Control and Customization In the Multiple Flightpath Docking Widget

In the Multiple Flightpath Docking Widget, I introduced several key features to enhance control and customization of flight tracks:

* **Select/Deselect All Checkbox:** I added two checkboxes that allow users to quickly select or deselect all flight tracks or operations with a single click, excluding the currently active flight track/operation. This feature improves efficiency, especially when working with multiple tracks at once.

* **Line Thickness Control:** Users can adjust the thickness of the flight track lines, with a default value set to 2.00.

* **Line Style Selection:** A dropdown menu enables users to choose between different line styles, including dashed, dotted, and dash-dot. The default style is solid, but it automatically changes based on user preference, allowing for more personalized visualization.

* **Line Transparency Adjustment:** This feature allows users to control the transparency of flight track lines. The default is set to 100% opacity, but users can reduce it for better visibility when multiple tracks overlap.

![image](https://github.com/user-attachments/assets/cbed1c9a-d017-4199-a5d7-0328ca86e83f)
### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2428
* https://github.com/Open-MSS/MSS/pull/2471 (tests)

***
## Feature 4: Automatic Distinct Color Selection

Previously, when creating new flight tracks in the Multiple Flightpath Docking Widget, the default color was always blue. Since the widget allows for plotting multiple flight tracks simultaneously, this often led to confusion in distinguishing between tracks. To solve this, I implemented an automatic distinct color selection feature.

Now, whenever a new flight track or operation is created, it is automatically assigned a different color from a predefined list of RGB color tuples. This ensures that each flight track is visually distinct, eliminating the confusion caused by multiple tracks sharing the same color.

The mechanism also prevents color repetition, ensuring that no two flight tracks have the same color. If all the colors in the list are used, a reset mechanism is triggered, allowing the color assignment to begin again without causing overlaps.

![image](https://github.com/user-attachments/assets/8c3081ed-78a3-49e8-bc6b-b3ff0877f245)

### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2428
* https://github.com/Open-MSS/MSS/pull/2471 (tests)
***
## Feature 5: Fix the Multiple Flightpath Docking Widget UI

In the previous implementation, users were unable to change the line style of the active flight track via the docking widget—this functionality was restricted to the Top View Option Widget. However, when users attempted to change the active flight track's line style through the docking widget, the UI would hide and unhide buttons without any clear feedback, leading to confusion.

I resolved this issue by implementing a more intuitive behavior. Now, the buttons in the docking widget are automatically disabled for the active flight track, making them unclickable. Additionally, a clear message is displayed to inform users that the line style for the active flight track can only be modified via the Top View Option Widget. This ensures that users understand why the controls are disabled and guides them to the correct location for making changes, improving both functionality and user experience.

### Pull Requests:
* https://github.com/Open-MSS/MSS/pull/2428