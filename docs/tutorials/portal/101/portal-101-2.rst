.. _portal-101-2:

################################################
101.2. Query the Prompt Products Database (PPDB)
################################################

For the Portal Aspect of the Rubin Science Platform (RSP) at data.lsst.cloud.

**Data Release:** Prompt Products

**Last verified to run:** 2026-12-01

**Learning objective:** Set up and execute a spatial query in the Prompt Products Database (PPDB) with the Portal's graphical user interface (UI), without writing ADQL.

**LSST data products:** ``ppdb.DiaObject`` table

**Credit:** Originally developed by the Rubin Community Science team.
Please consider acknowledging them if this tutorial is used for the preparation of journal articles, software releases, or other tutorials.

**Get Support:** Everyone is encouraged to ask questions or raise issues in the `Support Category <https://community.lsst.org/c/support/6>`_ of the Rubin Community Forum.
Rubin staff will respond to all questions posted there.

----

**1. Log into the RSP and enter the Portal Aspect.**
In a web browser go to `data.lsst.cloud <https://data.lsst.cloud/>`_, log in and click on the "Portal" panel.

.. figure:: images/portal-101-2-1.png
    :name: portal-101-2-1
    :alt: Image of the Rubin Science Platform landing page.  Select Portal Aspect.

    Figure 1: Log into the Portal Aspect of the Rubin Science Platform at data.lsst.cloud.

**2. Select the "Prompt Catalogs" tab**

Click on the “Prompt Catalogs” tab at the top (Figure 2).

.. figure:: images/portal-101-2-2.png
    :name: portal-101-2-2
    :alt: Click the Prompt Catalogs tab.

    Figure 2: Click on the “Prompt Catalogs” tab.


**3. Find additional information.**

In the "Prompt Catalogs" tab (Figure 2) use the mouse to hover over the components of the UI or click on the question marks, to see pop-up explanations of the functionality.
Hover mouse within a description box to reveal three dots on the right side of the cell.
Click the three dots and select “View full text” to view the full description of the information (Figure 3).

.. figure:: images/portal-101-2-3.png
    :name: portal-101-2-3
    :alt: Click the three dots to the right of a description cell to view the full text of the description.

    Figure 3: Find additional information by clicking on the three dots in a  description cell.


**4. Set up PPBD spatial query.**

**4.1 Select the table to query.**

In the Tables dropdown menu, to the right of the Tables Collection box, verify default table ``ppdb.DiaObject`` is shown (Figure 4).
Additional tables can be explored by using the drop-down arrow on the right.

.. figure:: images/portal-101-2-4.png
    :name: portal-101-2-4
    :alt: Verify ppdb.DiaObject table is selected in the Tables drop down box.

    Figure 4: Select ppdb.DiaObject table.


**4.2 Enter constraints.**

Under the Enter Constraints section, enter “151.5925, 1.1583” into the Spatial “Coordinates or Object Name” field.
Change the radius from 10 arcseconds to 100 arcseconds. Click “Search” in the lower left corner.


.. figure:: images/portal-101-2-5.png
    :name: portal-101-2-5
    :alt: Enter constraints, add RA/DEC, search radius.

    Figure 5: Enter Spatial constraints and click “Search”.


**4.3. Review results.**

When the query is completed, the Results tab will populate with the returned data.
Figure 6 shows the “Coverage” map in the upper-left corner, the default plot (RA versus Dec), and a data table at the bottom of the screen.
This search is limited by a small radius, this query returns 68 diaObjects.
Click an individual row in the data table to highlight the corresponding object on both the map and the plot. 
Users can record the associated diaObjectId for any object of interest.
A known superrnova can be found in this query diaObjectId = 170028510695916335. Scroll to find the diaObjectId and then click on the row.  
The Coverage map and Active Chart will highlight the object.

.. figure:: images/portal-101-2-6.png
    :name: portal-102-2-6
    :alt: Review results.

    Figure 6: Review results. In the table, scroll down to find the diaObjectId ending in 335 to find the supernova.


**5. Convert UI Assisted query into ADQL query.**

To convert a UI assisted query into an ADQL query, click on the “Prompt Catalogs” tab at the top of the portal interface to go back to the UI search.
Next, click on the “Populate and edit ADQL” button at the bottom (Figure 7).

.. figure:: images/portal-101-2-7.png
    :name: portal-102-2-7
    :alt: Switch query from UI assist to ADQL.

    Figure 7: Switch query from UI assist to ADQL.


The portal will switch to the Advanced ADQL screen (Figure 8) and display an ADQL query based on the constraints specified in the previous screen.
If needed, users can modify the query in this window.
Click “Search” at the lower-left corner to submit the query. Click “UI assisted” at the top right to switch back to the UI window.

.. figure:: images/portal-101-2-8.png
    :name: portal-102-2-8
    :alt: ADQL query based on the UI assist query.

    Figure 8: Advanced ADQL window with ADQL query based on the UI assist query.
