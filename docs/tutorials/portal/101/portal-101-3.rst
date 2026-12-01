.. _portal-101-3:

######################################
101.3. Plot a lightcurve from the PPDB
######################################

For the Portal Aspect of the Rubin Science Platform (RSP) at data.lsst.cloud.

**Data Release:** Prompt Products

**Last verified to run:** 2026-12-01

**Learning objective:** Extract and plot a light curve of a known supernova.

**LSST data products:** ``ppdb.DiaObject``, ``ppdb.DiaForcedSource``

**Credit:** Originally developed by the Rubin Community Science team.
Please consider acknowledging them if this tutorial is used for the preparation of journal articles, software releases, or other tutorials.

**Get Support:** Everyone is encouraged to ask questions or raise issues in the `Support Category <https://community.lsst.org/c/support/6>`_ of the Rubin Community Forum.
Rubin staff will respond to all questions posted there.

----

**1. Log into the RSP and enter the Portal Aspect.**

In a web browser, go to `data.lsst.cloud <https://data.lsst.cloud/>`_, log in, and click on the "Portal" panel.

A known supernova serves as the starting point for this tutorial.
First, a light curve is retrieved from the ``diaForcedSource`` table.
The workflow is then extended to a more realistic scenario in which only an approximate sky position is available.
An ADQL table join is used to identify sources within the search area and retrieve their light curves, enabling the likely counterpart to be identified.

**1.1. Select “Prompt Catalogs” tab.**

Select the "Prompt Catalogs” tab (Figure 1).

.. figure:: images/portal-101-3-1.png
    :name: portal-101-3-1
    :alt: Select Prompt Catalogs tab.

    Figure 1: Select “Prompt Catalogs” tab.

**1.2. Use “Edit ADQL” to retrieve light curve.**

Click on "Edit ADQL" at upper right shown in Figure 1.
Enter the following ADQL statement and click "Search" at lower left (Figure 2).
This query will return all forced photometry measurements for a known supernova, diaObjectId = 170028510695916335.


.. code-block:: SQL

   SELECT diaForcedSourceId,diaObjectId,ra,dec,psfFlux,psfFluxErr,midpointMjdTai,scienceFlux,scienceFluxErr,
          band
   FROM ppdb.DiaForcedSource
   WHERE (diaObjectId =170028510695916335)


.. figure:: images/portal-101-3-2.png
    :name: portal-101-3-2
    :alt: Enter ADQL query to retrieve the light curve of a known supernova.

    Figure 2: Enter ADQL query to retrieve the light curve of a known supernova.


**1.3. Review “Results” tab.**

Results Tab from the ADQL query search are shown in Figure 3.
The upper-right shows a coverage map with the supernova shown in a pink box.
Users can use mouse scroll functions to zoom in. The upper-left shows a default plot of RA versus Dec.
The bottom table lists 68 diaForcedSourceId measurements on the diaObjectId.

.. figure:: images/portal-101-3-3.png
    :name: portal-101-3-3
    :alt: Results tab for the ADQL query.

    Figure 3: Results tab for the ADQL query.


**1.4. Plot lightcurve.**

To plot the light curve, click on the gear icon in the upper-right “Active Chart” area. A “Plot Parameters” pop-up will appear (Figure 4).
Click in the “X:” box and select “midpointMjdTai”.  Click in the “Y:” box and select “psfFlux”. Click “Apply” then close.

.. figure:: images/portal-101-3-4.png
    :name: portal-101-3-4
    :alt: Plot psfFlux versus midpointMjdTai.

    Figure 4: Plot psfFlux versus midpointMjdTai.


**1.5. Use “Group by:” to color code data by filter.**

The light curve in the previous plot can be altered so that the data points are color coded by filter band (Figure 5).
Click the gear icon again.  The “Plot Parameters” window will pop up again with “Modify Trace” selected.
Click on the “Group by:” box and select “band” to retrieve a color-coded plot (Figure 6).

.. figure:: images/portal-101-3-5.png
    :name: portal-101-3-5
    :alt: Use “Group by:” option to color-code plot by filter.

    Figure 5: Alter the plot with “Group by:” to add color coding.

.. figure:: images/portal-101-3-6.png
    :name: portal-101-3-6
    :alt: Final light curve.

    Figure 6: Final light curve with filter band color coding.


**2. Retrieve light curve with a table JOIN.**

The first scenario in this tutorial demonstrates how to retrieve a light curve with the diaObjectId of a known object.
This section demonstrates how to use an ADQL table JOIN to investigate a region of space to identify variable objects and retrieve a light curve in one step.

NOTE: The ADQL code provided below uses a small spatial query to limit the number of variable objects returned.
This use-case assumes the user knows the general coordinates of an object and is looking for variable sources in the vicinity of those coordinates.


**2.1. Perform new ADQL query.**

Using an ADQL table JOIN allows the user to locate diaObjects and retrieve light curves in one step.
As a precaution, this technique should only be used with limited spatial constraints, temporal constraints, and quality cuts.
Otherwise, the results will be overwhelmed with entries of only one or two variable objects with many diaForcedSource measurements.
For this example query, the spatial query is small and centered on the known supernova from part 1 of this tutorial and the number of diaSources is set to greater than 50.

Return to the “Prompt Catalogs” tab (Figure 7), select “Edit ADQL” in the upper right corner, enter the following ADQL query into the query box, and then click “Search” at the lower left corner. 

.. code-block:: SQL

   SELECT dobj.diaObjectId, dobj.ra, dobj.dec, dobj.nDiaSources, dfs.diaForcedSourceId, dfs.psfFlux, dfs.psfFluxErr, dfs.midpointMjdTai, dfs.band
   FROM ppdb.DiaObject as dobj
   JOIN ppdb.DiaForcedSource as dfs ON dobj.diaObjectId = dfs.diaObjectId
   WHERE CONTAINS(POINT('ICRS', dobj.ra, dobj.dec),CIRCLE('ICRS', 151.5926167, 1.1583849, 0.2))=1
   AND dobj.nDiaSources > 50
   AND dfs.midpointMjdTai BETWEEN 61000 AND 61300

.. figure:: images/portal-101-3-7.png
    :name: portal-101-3-7
    :alt: Enter new ADQL query.

    Figure 7: Enter new ADQL query.

**2.2. Review results.**

The previous ADQL query retrieves 7 diaObjects within 0.2 degrees from the known supernova.
To limit the results further, the query contains a temporal restriction and finds objects with greater than 50 forced source measurements.

.. figure:: images/portal-101-3-8.png
    :name: portal-101-3-8
    :alt: Review results.

    Figure 8: Review results from ADQL query with table JOIN.

**2.2. Plot Light curves for all objects retrieved.**

Click on the gear icon in the “Active Chart” section and select ``midpointMjdTai`` for the X: axis and ``psfFlux`` for the Y: axis (see Figure 5),
and then click apply to retrieve the light curve for all 7 objects.

.. figure:: images/portal-101-3-9.png
    :name: portal-101-3-9
    :alt: Change “Active Chart” parameters to display light curves.

    Figure 9: Change “Active Chart” parameters to display light curves.


**2.3. Select one object from diaObjectId to view light curve.**

Click within the drop-down table header box to select one object to see the light curve of that object within the time restrictions shown in the ADQL query. Click “Apply” (Figure 10).

.. figure:: images/portal-101-3-10.png
    :name: portal-101-3-10
    :alt: Select diaObjectId to display light curve.

    Figure 10: Select diaObjectId to display light curve of that object.


**2.4. Review results.**

Results are shown in Figure 11.  Group the results by band as shown in Figure 6 above. Select a different diaObjectId to view the light curve.

.. figure:: images/portal-101-3-11.png
    :name: portal-101-3-11
    :alt: Review light curve of selected object.

    Figure 11: Review the light curve of a selected object.

