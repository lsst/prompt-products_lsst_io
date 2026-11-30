.. _catalogs-ss-observation:

##############
SS observation
##############

.. important::

   Prompt catalogs are not yet available.


Rubin's observations of Solar System objects accepted by the Minor Planet Center (MPC), each with the measurement it was submitted from.

* Schema: `PPDB SS Observation table <https://sdm-schemas.lsst.io/ppdb.html#SSObservation>`_

Access
======

As of Nov 30 2026, the SS tables are accessible via the TAP service.
In early 2027, these tables will become accessible via the Butler (see the `timeline for early science <https://rubinobservatory.org/for-scientists/resources/early-science>`_).

TAP
---

* |ss_observation_doi|
* Table name: ``SSObservation``


Description
===========

A "Solar System object" is a moving object for which one or more signal-to-noise ratio (SNR) >=5 difference image detections (``DIASources``) or direct image detections (``Sources``) have been linked together either as an association to a previously known small body or as a new discovery and has been accepted by the Minor Planet Center (MPC).

The ``SSObservation`` table includes one row per MPC record (obs_sbn) of each moving object observation that Rubin submitted to and was accepted by the MPC.
In addition to measured astrometry and photometry, ``SSObservation`` also includes ephemeris quantities computed from ``mpc_orbits``.
The table includes the ``DiaSource``- or ``Source``-like columns for the difference image detection or direct image detection from which the Rubin observation was submitted to the MPC.
This makes the ``SSObservation`` table independent of the PPDB ``DiaSource`` table, and there should thus never be a need to join the ``SSObservation`` and ``DiaSource`` tables.
The ``SSObservation`` table includes observations from reprocessed earlier data (e.g., `Data Preview 1 (DP1) <https://dp1.lsst.io/>`_ and `Data Preview 2 (DP2) <https://dp2.lsst.io/>`_), covering a longer period than the PPDB's alerts, so many rows in the ``SSObservation`` table do not have a counterpart in the ``DiaSource`` table.

The ``SSObservation`` table includes the following key columns:

- ``obsid``, ``obssubid``, ``trksub``, ``trkid``, ``submission_id``, and ``status``: identifying information about the MPC's record of the observation,
- ``measuredOn``: the kind of image the observation was measured on: 'difference' for a ``DiaSource`` or 'science' for a ``Source``,
- ``processing``, ``processingTable``: which processing the measurement comes from (e.g., ``AP-DS`` for alert production, ``DP2-DS`` for the DP2 reprocessing),
- ``diaSourceId`` or ``sourceId``: identifies the measurement with the above processing (only ``AP-DS`` measurements are in the PPDB's ``DiaSource`` table with the full measurement included in the ``SSObservation`` table),
- ``ap03Flux``, ``ap06Flux``, ``ap25Flux`` (and their magnitudes): 3-, 6-, and 25-pixel aperture photometry, for ``Source`` rows only,
- ``ssObjectId`` and ``designation``: the object the MPC identified the observation with; note that both fields are NULL for observations in the MPC's `'Isolated Tracklet File' <https://docs.minorplanetcenter.net/mpc-ops-docs/identifications/>`_ (``status`` ='I') when the observation is accepted but not yet identified witha known object (and rarely, ``ssObjectId`` is also NULL fora n object missing from ``mpc_orbits``),
- ``midpointMjdTai``: exposure midpoint at the source's position, corrected for the shutter's motion; ``midpointMjdTai_flag`` is true where no correction is available and the visit's midpoint is used instead,
- ``ephRa``, ``ephDec``, and the other ``eph`` columns: predicted position, it's uncertainty (``ephRaErr``, ``ephDecErr``, ``ephRa_ephDec_Cov``), and the position angles of the anti-Sun and anti-motion directions (``ephAntiSunPA``, ``ephAntiMotionPA``), useful for tails.

**Joins:** The ``SSObservation`` table can be joined to the :doc:`SSObject <ss_object>` table to obtain Rubin-derived object-level photometry and summary properties (using the ``ssObjectId`` or ``designation``), to the :doc:`NearbySSO <nearby_sso>` tables to retrieve the nearest predicted known Solar System object per ``DiaSource`` (using ``ssObjectId`` or ``designation``), and to the :doc:`mpc_orbits <mpc_orbits>` table for the orbit (using the ``designation`` only).

**Updates:** The PPDB contains all alerts from roughly September 2025 onwards as well as the accumulated Solar System tables. The ``SSObservation`` catalog is rebuilt daily from the moving object observations Rubin submits to and are accepted by the MPC. An observation appears only after the MPC has accepted and published it, so the table lags the alert stream.

Processing
----------

The SS observation catalog is the result of :doc:`/processing/moving/index`.

Tutorials
---------

See the 200-level catalog :doc:`/tutorials/index` for a notebook on the SS observation table.