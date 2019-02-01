##* [Mission Support System’s Documentation](https://mss.readthedocs.io/en/stable)

https://mss.readthedocs.io/en/stable/_static/mss-logo.png

About MSS- Mission Support System
---------------------------------

MSS is a software that was written by scientists in the field of atmospheric science. The purpose was 
to have a tool that simplifies the process for planning a scientific flight in which parameters of the atmosphere are measured. The measurement of these parameters, that are the chemical composition of trace gases, temperature or aerosol particle characteristics are needed to improve the scientific understanding of the processes in the atmosphere. This is of significant importance for the understanding for example of climate change of the recovery of the ozone hole.

Typically scientific research flights are conducted to answer different scientific questions. Forecasts of relevant parameters by a model simulation for a specific location give hints where to fly, to answer the scientfic questions by measurements. A lot of other conditions apply to research flights, that are 
MSS helps to optimize 




For discussion of the possibilites of the research flights, the Mission Support System (MSS) was developed. This software helps to review a big amount of metereological and model data by viewing the forecasted parameters of interest along possible regions of a proposed flight path. Data and possible flight paths can be displayed on a hoizontal view (map projection) or on a vertical view (along the proposed flight path). Flight paths can be constructed and modified on these views. Exchange through a waypoint table is also possible.

Further details:
http://www.geosci-model-dev.net/5/55/2012/gmd-5-55-2012.pdf

Getting started
https://bitbucket.org/wxmetvis/mss/wiki/GSOC2019/Getting Started



-   What software are you creating?

    We develop the Mission Support System. It is a client/server application. This is used to create flightplans and discuss these with pilots of research aircraft. These carry a comprehensive scientific payload comprised of data aquisition instruments by different companies and research institutions. The flightpath is designed by local and remote scientists based on meterologic forecast data on the QT5 MSS gui application.
    
-   Why is it interesting?
    
    We already have added support for several OWS data providers and are able to serve data of our own. The architecture of the software package enables its use in countries with a poor internet connection. For our atmospheric measurements, we often have to go to remote regions that lack high speed internet. Improving the software will improve the quality of the research flights and will also enable its use for other scientific areas, e.g. planning of ship routes
    
-   Who uses it?
     
    It is used mainly by scientists of various institutions involved in scientific aircraft based missions, including universities and the German research institutions DLR, KIT, and Forschungszentrum Jülich.
    
-   What languages is it written in?
    
    Python
    
-   How is it going to change the world?

    The software already did a small change, it enabled scientific groups to share aircraft flight hours because they could plan flights dedicated to several different scientific aims. Such, it was already possible to generate more complicated and effective research flights for the German HALO aircraft and the Russian Geophysica aircraft, thus spending the taxpayers money more wisely to get better scientific results.