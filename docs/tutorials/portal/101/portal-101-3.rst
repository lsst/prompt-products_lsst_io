.. _portal-101-3:

######################################
101.3. Plot a lightcurve from the PPDB
######################################

For the Portal Aspect of the Rubin Science Platform (RSP) at data.lsst.cloud.

**Data Release:** Prompt Products

**Last verified to run:** 2026-12-11

**Learning objective:** Extract and plot a light curve of a known supernova.

**LSST data products:** ``ppdb.DiaObject``, ``ppdb.DiaSource``, ``ppdb.DiaForcedSource``

**Credit:** Originally developed by the Rubin Community Science team.
Please consider acknowledging them if this tutorial is used for the preparation of journal articles, software releases, or other tutorials.

**Get Support:** Everyone is encouraged to ask questions or raise issues in the `Support Category <https://community.lsst.org/c/support/6>`_ of the Rubin Community Forum.
Rubin staff will respond to all questions posted there.

----

**1. Log into the RSP and enter the Portal Aspect.**

In a web browser, go to `data.lsst.cloud <https://data.lsst.cloud/>`_, log in, and click on the "Portal" panel.

A known supernova serves as the starting point for this tutorial.
First, a light curve is retrieved from the ``ppdb.diaForcedSource`` table.
Next, the difference-image PSF flux detections for SN 2026aeud is plotted using an ADQL table join on the ``ppdb.DiaObject`` and ``ppdb.DiaSource`` tables.

**2. Select “Prompt Catalogs” tab.**

Select the "Prompt Catalogs” tab (Figure 1).

.. figure:: images/portal-101-3-1.png
    :name: portal-101-3-1
    :alt: Select Prompt Catalogs tab.

    Figure 1: Select “Prompt Catalogs” tab.

**3. Use ADQL to retrieve light curve.**

Click on "Edit ADQL" at upper right shown in Figure 1.
Enter the following ADQL statement and click "Search" at lower left (Figure 2).
This query will return all forced photometry measurements for a known supernova, ``diaObjectId`` = 171141218388934752.


.. code-block:: SQL

   SELECT diaForcedSourceId,diaObjectId,ra,dec,psfFlux,psfFluxErr,midpointMjdTai,scienceFlux,scienceFluxErr,
          band
   FROM ppdb.DiaForcedSource
   WHERE (diaObjectId =171141218388934752)


.. figure:: images/portal-101-3-2.png
    :name: portal-101-3-2
    :alt: Enter ADQL query to retrieve the light curve of a known supernova.

    Figure 2: Enter ADQL query to retrieve the light curve of a known supernova.


**4. Review “Results” tab.**

Results Tab from the ADQL query search are shown in Figure 3.
The upper-right shows a coverage map with the supernova shown in a red box.
Users can use mouse scroll functions to zoom in. The upper-left shows a default plot of RA versus Dec.
The bottom table lists 32 ``diaForcedSourceId`` measurements on the ``diaObjectId``.

.. figure:: images/portal-101-3-3.png
    :name: portal-101-3-3
    :alt: Results tab for the ADQL query.

    Figure 3: Results tab for the ADQL query.


**5. Plot lightcurve.**

To plot the light curve, click on the gear icon in the upper-right “Active Chart” area. A “Plot Parameters” pop-up will appear (Figure 4).
Click in the “X:” box and select ``midpointMjdTai``.  Click in the “Y:” box and select ``psfFlux``. Click “Apply” then close.

.. figure:: images/portal-101-3-4.png
    :name: portal-101-3-4
    :alt: Plot psfFlux versus midpointMjdTai.

    Figure 4: Plot psfFlux versus midpointMjdTai.


**6. Open "Plot Parameters" to modify the plot.**

The light curve in the previous plot can be altered so that the data points are color coded by filter band (Figure 5).
Click the gear icon again.  The “Plot Parameters” window will pop up again with “Modify Trace” selected.


.. figure:: images/portal-101-3-5.png
    :name: portal-101-3-5
    :alt: Use “Group by:” option to color-code plot by filter.

    Figure 5: Alter the plot with “Group by:” to add color coding.

**7. Use “Group by:” to color code data by filter.**

Click on the “Group by:” box and select “band” to retrieve a color-coded plot (Figure 6).

.. figure:: images/portal-101-3-6.png
    :name: portal-101-3-6
    :alt: Final light curve.

    Figure 6: Final light curve with filter band color coding.
