**Student:** Shivashis Padhi

**Organization:** Mission Support System(under The Python Software Foundation)

**Mentors:** Reimar Bauer, Jens-Uwe Grooß

[Project link on GSoC](https://summerofcode.withgoogle.com/projects/#5142931374080000)

[Development blogs on Python-GSoC's platform](https://blogs.python-gsoc.org/en/plant99s-blog/)

### Abstract ###

Mission Support System is a flight planning software which a researcher can use to analyze predicted atmospheric data, and plan a flight-path with 3D way-points. The software in the present state allows editing by a single user per flight-path. To share this work, one has to export the work as a $name.ftml file and send it to other researchers for further planning. This back and forth communication not only consumes a lot of human efforts and time, but also can be frustrating when the number of researchers involved in a project is bigger, say >=3.

I propose a solution to this problem, the development of Mscolab which stands for "Mission Support Collaboration". mscolab server would facilitate real-time, collaborated editing of flight-paths by authorized users. By design, it will also provide a chat facility for the users who are collaborating on the project. Its UI would be a part of msui, the core User Interface module of mss. It would additionally provide insights about temporal changes related to waypoints and the users who created them, for analytics purpose. mscolab-server will be a standalone server built with Python, Flask, and python-socketio.

### Documentation ###

User documentation can be found [here](https://docs.google.com/document/d/1TKanCW7kgNS9Qy1pQZd_Ovt8zZ6tH2RkOJkl2nM1qvs/edit?usp=sharing).

Developer documentation, containing design of mscolab can be found [here](https://docs.google.com/document/d/1TKanCW7kgNS9Qy1pQZd_Ovt8zZ6tH2RkOJkl2nM1qvs/edit?usp=sharing).

Both the documentation will be shifted to [mss' rtfd docs](https://mss.readthedocs.io/) when mscolab is prepared for deployment.

### Development ###

[This](#) is a Pull Request to mscolab's `develop` branch containing commits I made during GSoC-19(except [f3b94a5](https://bitbucket.org/wxmetvis/mss/commits/569343813e22ded8611763cc063c00b7d823d25c), and [f5e740b](https://bitbucket.org/wxmetvis/mss/commits/c7bc7dc1c8671807362dec9e15a2fdeaeb3d5178)).

Apart from that, following is a list of PRs with links against the idea of the PR.

|**Topic**|**Link to PR**|
|---|---|
|Upto users and basics of sockets|https://bitbucket.org/wxmetvis/mss/pull-requests/647|
|Upto sockets|https://bitbucket.org/wxmetvis/mss/pull-requests/648|
|Chat API|https://bitbucket.org/wxmetvis/mss/pull-requests/649/|
|Files API|https://bitbucket.org/wxmetvis/mss/pull-requests/650|
|Change related handlers|https://bitbucket.org/wxmetvis/mss/pull-requests/652|
|API integration tests|https://bitbucket.org/wxmetvis/mss/pull-requests/655|
|Mscolab window, authentication|https://bitbucket.org/wxmetvis/mss/pull-requests/657|
|Autosave mode|https://bitbucket.org/wxmetvis/mss/pull-requests/661|
|Project Window|https://bitbucket.org/wxmetvis/mss/pull-requests/674|
|Undo/redo feature|https://bitbucket.org/wxmetvis/mss/pull-requests/675|
|Refactor demodata setup, improve UX|https://bitbucket.org/wxmetvis/mss/pull-requests/677/|
|Fix bugs, make more features of mscolab real-time|https://bitbucket.org/wxmetvis/mss/pull-requests/686/ |

**Note:** Code blocks marked `# ToDo` has been marked as prospective places, code can be improved or refactored in future.

### Further steps and future scope ###

Description

### Demonstration ###

Demonstration

### Acnowledgement ###

Acknowledgement