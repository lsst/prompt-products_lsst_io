.. _catalogs-ss-object:

#########
SS object
#########

.. important::

   Prompt catalogs are not yet available.


Per-object properties of the Solar System objects with Rubin observations accepted by the Minor Planet Center (MPC).

Schema: `PPDB SSObject table <https://sdm-schemas.lsst.io/ppdb.html#SSObject>`_


Access
======

As of Nov 30 2026, the SS tables are accessible via the TAP service.
In early 2027, these tables will become accessible via the Butler (see the `timeline for early science <https://rubinobservatory.org/for-scientists/resources/early-science>`_).

TAP
---

* |ss_object_doi|
* Table name: ``SSObject``


Description
===========

A "Solar System object" is a moving object for which one or more signal-to-noise ratio (SNR) >=5 difference image detections (``DIASources``) or direct image detections (``Sources``) have been linked together either as an association to a previously known small body or as a new discovery and has been accepted by the Minor Planet Center (MPC).

``SSObject`` has one row per Solar System object with at least one Rubin observation accepted by the Minor Planet Center (MPC), whether Rubin discovered the object or observed a known one. Its values are computed from those observations (the object’s ``SSObservation`` rows) and from the object’s MPC orbit (in the ``mpc_orbits`` table).

The ``SSObject`` table includes:

- ``ssObjectId`` and the unpacked primary provisional ``designation`` (note that the ``ssObjectId`` changes if the MPC changes the object’s primary ``designation`` (see :doc:`/processing/moving/index`)),
- total and per-band observation counts, the first observation epoch, and the observing arc,
- per-band  phase-curve fits (see below) and phase-angle ranges,
- extendedness summaries (``extendednessMin``, ``extendednessMedian``, ``extendednessMax``),
- and quantities derived from the input MPC orbit (``mpc_orbits``): the Tisserand parameter with respect to Jupiter and Earth minimum-orbit-intersection-distance quantities computed from the input MPC elements; these should not by themselves be used for hazard classification or close-approach prediction.

The ``SSObject`` table per-band absolute magnitudes were fitted to the associated PSF photometry with an H-G12 phase function, G12 limited to the range 0 to 1.
A 0.05 magnitude uncertainty floor was added in quadrature.
A robust initial fit was used to reject measurements beyond 10 sigma before the final least-squares fit.
If the slope cannot be constrained, ``{band}_slope_fit_failed`` is true. G12 is then fixed at 0.5 and only H is fitted; ``{band}_G12Err`` and the H-G12 covariance are NULL.
This happens when

- fewer than three points are usable,
- the observations span less than 5 degrees of phase angle,
- the fitted G12 lands at 0, 1, or 0.2, where the G12 function changes form, or
- the fit is singular.

Before using a fit, check ``{band}_slope_fit_failed``, compare ``{band}_nObsUsed`` and ``{band}_nObs``, and inspect the phase-angle coverage (``{band}_phaseAngleMin``, ``{band}_phaseAngleMax``) and fit statistics (``{band}_Chi2``). Treat sparsely sampled fits, and cross-band colors derived from them, with care.


**Joins:** The ``SSObject`` table can be joined to the :doc:`SSObservation <ss_observation>` table to obtain MPC-submitted observations (using the ``ssObjectId`` or ``designation``), to the :doc:`NearbySSO <nearby_sso>` tables to retrieve the nearest predicted known Solar System object per ``DiaSource`` (using ``ssObjectId`` or ``designation``), and to the :doc:`mpc_orbits <mpc_orbits>` table for the orbit (using the ``designation`` only).

**Updates:** The PPDB contains all alerts from roughly September 2025 onwards as well as the accumulated Solar System tables. The ``SSObject`` catalog is rebuilt daily from the moving object observations Rubin submits to and are accepted by the MPC (i.e., ``SSObservation``).

Processing
----------

The SS object catalog is the result of :doc:`/processing/moving/index`.

Tutorials
---------

See the 200-level catalog :doc:`/tutorials/index` for a notebook on the SS object table.