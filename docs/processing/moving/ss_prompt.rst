.. _moving-prompt:

##############################
Solar System prompt processing
##############################

.. image:: images/LSST-Solar-System-Processing-Infographic.png

The goal of the nightly Solar System Processing (SSP) pipeline is to link (identify) previously unknown ``SSObjects``, given an additional night of observing, and report the discoveries to the `Minor Planet Center <https://minorplanetcenter.net>`_ (MPC), as well as to compute physical (e.g., absolute magnitudes) and other auxiliary properties (e.g., predicted apparent magnitudes and coordinates in various coordinate systems) for known Solar System objects and their LSST observations.

The majority of the pipeline's processing occurs in daytime, after a night of observing.
The pipeline will deliver daily data products for Solar System objects in the form of catalogs: ``SSObject``, ``SSObservation``, ``mpc_orbits``, ``current_identifications``, ``numbered_identifications``, ``NearbySSO``, and ``DiaSource``, which are described in the :doc:`/products/catalogs/index` documentation.
The SSP pipeline is illustrated in the infographic provided above.
For more information on the moving object tracklet linking and orbit fitting algorithm, see :doc:`/processing/moving/ss_linking`.


The 24 hour processing cycle
============================

During operations, the pipeline will consist of the following steps that will repeat every 24 hours.

During nightly observing:

1. Alerts are produced within 60 seconds for all signal-to-noise ratio (SNR)>=5 ``DiaSources``. The Alert Production pipeline matches each ``DiaSource`` against the predicted positions of known Solar System objects; when it finds a match, the alert records the object's designation. For details on Solar System object association, see the :doc:`/processing/association/index` page.

During the day following nightly observing:

2. All SNR>=5 ``DiaSources`` detected on the previous night that have not been matched at a high confidence level to a known ``DiaObject``, ``SSObject``, or an artifact, are analyzed by the HelioLinC3D moving object linking algorithm for potential pairs that form tracklets (consisting of detections in three pairs of images for a given visit within 15 days) that are consistent with being on the same Keplerian orbit around the Sun. For more information on this algorithm, see :doc:`/processing/moving/ss_linking`.

3. Observations of known objects and new discoveries are submitted to the Minor Planet Center (MPC) using the standard data-exchange protocols (e.g., the ADES format). Single-night detections not yet linked to an object (singletons) are generally not being submitted to the MPC at present, at the MPC's request; the exceptions are mainly distant objects such as transneptunian objects (TNOs).

During the day before the coming night’s observing:

4. The most up-to-date ``mpc_orbits``, ``current_identifications``, and ``numbered_identifications`` catalogs are downloaded from the Minor Planet Center (MPC) and ingested into the Prompt Products database to obtain all previously submitted LSST discoveries and detections as well as discoveries and detections by other contemporaneous programs made during the past 24 hours.

5. The daily data product catalogs (PPDB) are updated to include the new Solar System object discoveries, updated orbits, and observations processed by the MPC. The ``SSObservation`` catalog is updated with all observations submitted to and accepted by the MPC for all corresponding ``SSObjects``, with the measurement from which it was submitted. The ``SSObject`` catalog is updated with the physical properties (e.g., absolute magnitudes, predicted apparent magnitudes, extendedness estimates, and light curve characteristics), recomputed from the ``SSObservations`` and current orbits. The ``NearbySSO`` catalog is updated with the nearest predicted known Solar System object for each ``DiaSource`` and predictions that matched no ``DiaSource``. In addition, predicted positions and magnitudes are recomputed from the current orbits.

6. The Solar System daily data products (``SSObject``, ``SSObservation``, ``NearbySSO``, ``mpc_orbits``, ``current_identifications``, and ``numbered_identifications`` tables) are released in the PPDB.

Production of Solar System PPDB tables
======================================

.. image:: images/LSST-Solar-System-Processing-Infographic-PPDB-production.png

The above infographic illustrates the process by which the Solar System PPDB tables are produced (see step 5 above).

Raw LSSTCam images are processed by Prompt Processing, which performs difference imaging and generates alerts.
The alerts are kept in the Alert Production Database (APDB; schema: `<https://sdm-schemas.lsst.io/apdb.html>`_) and accumulated in the PPDB (``DiaSource``, ``DiaObject``, ``DiaForcedSource``).
See the :doc:`/processing/association/index` page for more information on the association of known Solar System Objects (SSOs) during nighttime observations.

Each day, the Solar System tables are built from:

- the PPDB ``DiaSources`` (for ``NearbySSO``) and the measurements Rubin submitted to the MPC (for ``SSObservation``), which include measurements from reprocessed data (e.g., `Data Preview 1 (DP1) <https://dp1.lsst.io/>`_ and `Data Preview 2 (DP2) <https://dp2.lsst.io/>`_) and direct image ``Sources``,
- a snapshot of the MPC database: the orbit catalog, the designation tables, and the MPC's record of Rubin's accepted observations,
- the geometry of each visit and detector (WCS and detector footprints), used to place predicted positions on the focal plane, and
- each source's mid-exposure time corrected for the shutter's motion across the focal plane (a difference of up to about 0.24 s from the visit's midpoint).

Each MPC-accepted Rubin observation is matched to the measurement from which it was submitted, ephemerides of known objects are computed from the MPC orbits with the ASSIST integrator, and the tables are checked for internal consistency before they are released. Times in ``SSObservation`` and ``NearbySSO`` are corrected for the shutter's motion where a correction is available; ``DiaSource`` times, and the times in Rubin's past MPC submissions, are the visit's midpoint.

The Solar System PPDB tables include ``SSObservation``, ``SSObject``, ``NearbySSO``, ``mpc_orbits``, ``current_identifications``, and ``numbered_identifications``. For more information on each catalog, see the :doc:`/products/catalogs/index` pages.
