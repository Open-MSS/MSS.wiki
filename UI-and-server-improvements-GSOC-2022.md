# UI and server improvements 

**Student**: Jatin Jain

**Organization**: Python Software Foundation

**Sub-Organization**: Mission Support System

**Mentors**: Jörn, Reimar, and Christian

**Useful Links**:
* [Proposal](https://docs.google.com/document/d/1lxg9N7-l0XnLxQfw846D-aAIQ26nC-ACPdDFH-rT3zo/edit)
* [GSoC Project Page](https://summerofcode.withgoogle.com/programs/2022/projects/amkb9ZmF)
* [PSF Weekly Blogs](https://blogs.python-gsoc.org/en/jatinjs-blog/?page=1)

## Project Details

The Mission Support System (or short MSS) is a piece of software that scientists and meteorologists use to plan atmospheric research flights. It is a tool that shows weather conditions and other parameters. The scientists place waypoints for research flights using various sets of forecast data from web map services. 

The current topview canvas can only accomodate single flightpath on map. Sometimes, scientists need to compare multiple flightpaths, so my task is to plot multiple flightpaths.
I proposed a solution by developing a new dockwidget in topview, through which user a can activate multiple flightpaths/operations but only single flightpath/operation is editable. For better view, linewidth and color can also be changed. 

#### Multiple Flightpath Dockwidget
![Screenshot from 2022-11-07 03-20-08](https://user-images.githubusercontent.com/72596619/200197090-1d4b2248-3daf-4b66-8bdf-87868ced9dea.png)

#### Filter Flightpaths

If flighttrack is unused for more than 30 days, then it will be moved to inactive list.
![Screenshot from 2022-11-07 03-26-03](https://user-images.githubusercontent.com/72596619/200197307-58626279-a649-4557-a9d1-55bcc1da4f88.png)

#### Mscolab Chat Improvements

TImestamps of messages are displayed below messages.
![Screenshot from 2022-11-07 03-28-12](https://user-images.githubusercontent.com/72596619/200197394-20755667-abfd-4226-bcbf-3adfcb9808cb.png)

## Development

| Pull Request Contents                                                                                                                                                               | Links                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| <ul><li>Filter flight paths</li></ul>         | https://github.com/Open-MSS/MSS/pull/1488 |
| <ul><li>Mscolab Chat Improvements</li></ul>         | https://github.com/Open-MSS/MSS/pull/1508 |
| <ul><li>Multiple Flightpath on Topview(Part-1)</li></ul>         | https://github.com/Open-MSS/MSS/pull/1510 |
| <ul><li>Multiple Flightpath on Topview(Part-2)</li></ul>         | https://github.com/Open-MSS/MSS/pull/1544 |

## Final Project Outcome

1. MSUI users can now, compare and plot multiple flightpaths on topview.
2. Width of flightpath can be changed.
3. Timestamps are dislayed below each message in MSColab.
4. Mscolab Operations in use for more than 30 days, moved to inactive list.

## Future Scope

Some suggestions to further improve the MSUI would be:

1. Make a single class in multiple flightpath dockwidget and use it as a model for flighttracks and operations class.
2. Replace threading library, with Qt Thread.

## Acknowledgements

I would like to thank my mentors - Jörn, Reimar, and Christian for their continuous support throughout my project. The communication was clear.

I would also like to thank the PSF organization and the GSoC team for providing such a great opportunity to contribute to open source