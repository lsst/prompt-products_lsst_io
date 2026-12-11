.. _portal-101-2:

################################################
101.2. Query the Prompt Products Database (PPDB)
################################################

For the Portal Aspect of the Rubin Science Platform (RSP) at data.lsst.cloud.

**Data Release:** Prompt Products

**Last verified to run:** 2026-12-11

**Learning objective:** Set up and execute a spatial query in the Prompt Products Database (PPDB) with the Portal's graphical user interface (UI), without writing ADQL.

**LSST data products:** ``ppdb.DiaObject`` table

**Credit:** Originally developed by the Rubin Community Science team.
Please consider acknowledging them if this tutorial is used for the preparation of journal articles, software releases, or other tutorials.

**Get Support:** Everyone is encouraged to ask questions or raise issues in the `Support Category <https://www.rubin.community/c/support/6>`_ of the Rubin Community Forum.
Rubin staff will respond to all questions posted there.

----

**1. Log into the RSP and enter the Portal Aspect.**

In a web browser, go to `data.lsst.cloud <https://data.lsst.cloud/>`_, log in and click on the "Portal" panel.

.. figure:: images/portal-101-2-1.png
    :name: portal-101-2-1
    :alt: Image of the Rubin Science Platform landing page.  Select Portal Aspect.

    Figure 1: Log into the Portal Aspect of the Rubin Science Platform at data.lsst.cloud.

**2. Select the "Prompt Catalogs" tab and review "UI assisted" interface.**


Click the "Prompt Catalogs" tab at the top (Figure 2).
The default view is "UI assisted", which provides controls for selecting table collections, tables, and for entering search constraints.
Hover over interface elements or click the question mark icons to view brief explanations of available features.

.. figure:: images/portal-101-2-2.png
    :name: portal-101-2-2
    :alt: Click the Prompt Catalogs tab.

    Figure 2: Click on the “Prompt Catalogs” tab.


**3. Find additional information.**

Hover mouse within a description box of the table to reveal three dots on the right side of the cell.
Click the three dots and select “View full text” to view the full description (Figure 3).

.. figure:: images/portal-101-2-3.png
    :name: portal-101-2-3
    :alt: Click the three dots to the right of a description cell to view the full text of the description.

    Figure 3: Find additional information by clicking on the three dots in a description cell.



**4. Select the table to query.**

In the Tables dropdown menu, to the right of the Tables Collection box, verify default table ``ppdb.DiaObject`` is shown (Figure 4).
Additional tables can be explored by using the drop-down arrow on the right.

.. figure:: images/portal-101-2-4.png
    :name: portal-101-2-4
    :alt: Verify ppdb.DiaObject table is selected in the Tables drop down box.

    Figure 4: Select ppdb.DiaObject table.


**5. Enter constraints.**

For this example, input the coordinates of a known supernova (SN 2026aeud) to find the ``diaObjectId``.
In the "Enter Constraints" section, enter coordinates “63.469, -46.685” into the Spatial “Coordinates or Object Name” field.


.. figure:: images/portal-101-2-5.png
    :name: portal-101-2-5
    :alt: Enter constraints, add RA/DEC.

    Figure 5: Enter Spatial constraints.


**6. Generate an ADQL query from the UI assisted search.**

Searches can be constructed entirely within the "UI assisted" interface by adding constraints in the left hand constraint boxes or by adding values within the data table.
An optional method to construct a query is to use the ADQL functions within the portal.
After selecting the desired tables and entering search constraints, click "Populate and edit ADQL" (Figure 5 lower right) to generate the equivalent ADQL query (Figure 6).
The generated query is displayed in the ADQL editor and can be reviewed or modified before execution.

Note: The UI assisted view can be used to generate an initial ADQL query. However, changes made to the ADQL are not represented in the UI, and vice versa, unless the "Populate and edit ADQL" botton is used.


Toggle between the "UI assisted" and "Edit ADQL" views using the button in the upper-right corner.
Click Search (Figure 5 lower left) to execute the query from either the "UI assisted" interface or the "Edit ADQL" interface.



.. figure:: images/portal-101-2-6.png
    :name: portal-102-2-6
    :alt: Click "Populate and edit ADQL" to generate an ADQL query from the "UI assisted" interface.

    Figure 6: Click "Populate and edit ADQL" to generate an ADQL query from the "UI assisted" interface.


**7. Review results.**

When the query is complete, the Results tab will populate with the returned data.
Figure 7 shows the “Coverage” map in the upper-left corner, the default plot (RA versus Dec), and a data table at the bottom of the screen which contains the ``diaObjectId`` for the supernova. The next tutorial will demonstrate how to retrieve the light curve.


.. figure:: images/portal-101-2-7.png
    :name: portal-102-2-7
    :alt: Review results.

    Figure 7: Review results.

