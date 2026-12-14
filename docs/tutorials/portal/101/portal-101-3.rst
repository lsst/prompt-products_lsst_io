.. _portal-101-3:

######################################
101.3. Plot a lightcurve from the PPDB
######################################

For the Portal Aspect of the Rubin Science Platform (RSP) at data.lsst.cloud.

**Data Release:** Prompt Products

**Last verified to run:** 2026-12-14

**Learning objective:** Extract and plot a light curve of a known supernova.

**LSST data products:** ``ppdb.DiaObject``, ``ppdb.DiaSource``

**Credit:** Originally developed by the Rubin Community Science team.
Please consider acknowledging them if this tutorial is used for the preparation of journal articles, software releases, or other tutorials.

**Get Support:** Everyone is encouraged to ask questions or raise issues in the `Support Category <https://www.rubin.community/c/support/6>`_ of the Rubin Community Forum.
Rubin staff will respond to all questions posted there.

----

**1. Log into the RSP and enter the Portal Aspect.**


This tutorial demonstrates two methods for retrieving a light curve of the known supernova SN 2026aeud from the ``ppdb.DiaSource`` table.
The first uses the ``diaObjectId`` identified in the preceding tutorial, while the second uses the supernova's spatial coordinates and an ADQL join between the ``ppdb.DiaObject`` and ``ppdb.DiaSource`` tables.


In a web browser, go to `data.lsst.cloud <https://data.lsst.cloud/>`_, log in, and click on the "Portal" panel.


**2. Select “Prompt Catalogs” tab.**

Select the "Prompt Catalogs” tab (Figure 1).

.. figure:: images/portal-101-3-1.png
    :name: portal-101-3-1
    :alt: Select Prompt Catalogs tab.

    Figure 1: Select “Prompt Catalogs” tab.

**3. Use ADQL to retrieve light curve.**

Click on "Edit ADQL" at upper right shown in Figure 1.
Enter the following ADQL statement and click "Search" at lower left.
This query will return all difference-image photometry measurements for a known supernova, ``diaObjectId`` = 171141218388934752.


.. code-block:: SQL

   SELECT diaSourceId,diaObjectId,ra,dec,psfFlux,psfFluxErr,midpointMjdTai,scienceFlux,scienceFluxErr,
          band
   FROM ppdb.DiaSource
   WHERE (diaObjectId =171141218388934752)


.. figure:: images/portal-101-3-2.png
    :name: portal-101-3-2
    :alt: Enter ADQL query to retrieve the light curve of a known supernova.

    Figure 2: Enter ADQL query to retrieve the light curve of a known supernova.


**4. Review “Results” tab.**

Results Tab from the ADQL query search are shown in Figure 3.
The upper-left shows a coverage map with the supernova shown in a purple box.
Users can use mouse scroll functions to zoom in. The upper-right shows a default plot of RA versus Dec.
The bottom table lists 38 ``diaSourceId`` measurements on the ``diaObjectId``.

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

**8. Retrieve light curve with a table JOIN ADQL query.**

To demonstrate the second method of retrieving a light curve, return to the “Prompt Catalogs” tab (Figure 7), select “Edit ADQL” in the upper right corner, enter the following ADQL query into the query box, and then click “Search” at the lower left corner.
This query uses spatial query and a table join and retrieves measurements from the ``ppdb.DiaObject`` and ``ppdb.DiaSource`` tables.
Applying constraints to both tables improves query efficiency by reducing the amount of data that must be searched and processed.
This example uses spatial constraints, but other science cases may require different constraints.

.. code-block:: SQL

    SELECT diao.diaObjectId, diao.ra, diao.dec, dias.psfFlux, dias.psfFluxErr, dias.band, dias.midpointMjdTai
    FROM ppdb.DiaObject AS diao
    JOIN ppdb.DiaSource AS dias ON dias.diaObjectId = diao.diaObjectId
    WHERE CONTAINS(POINT('ICRS', diao.ra, diao.dec),
                   CIRCLE('ICRS', 63.469749, -46.685906, 1.0/3600.0)) = 1
    AND CONTAINS(POINT('ICRS', dias.ra, dias.dec),
                   CIRCLE('ICRS', 63.469749, -46.685906, 1.0/3600.0)) = 1


.. figure:: images/portal-101-3-7.png
    :name: portal-101-3-7
    :alt: Enter new ADQL query.

    Figure 7: Enter new ADQL query.


**9. Review results.**

Follow the steps outlined in steps 5 and 6 above to plot a light curve with band color coding.

.. figure:: images/portal-101-3-8.png
    :name: portal-101-3-8
    :alt: Review results of the table join light curve.

    Figure 8: Review light curve generated from a table join.
