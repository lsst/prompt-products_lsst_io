.. _catalogs-mpc-orbits:

##########
MPC orbits
##########

.. important::

   Prompt catalogs are not yet available.


The orbit catalog produced by the `Minor Planet Center <https://minorplanetcenter.net/>`_ (MPC).

* Schema: `PPDB MPC orbits table <https://sdm-schemas.lsst.io/ppdb.html#mpc_orbits>`_

Access
======

As of Nov 30 2026, the SS tables are accessible via the TAP service.
In early 2027, these tables will become accessible via the Butler (see the `timeline for early science <https://rubinobservatory.org/for-scientists/resources/early-science>`_).


TAP
---

* |mpc_orbits_doi|
* Table name: ``mpc_orbits``


Description
===========

The `Minor Planet Center <https://minorplanetcenter.net/>`_ (MPC) is the single worldwide location for receipt and distribution of positional measurements of small bodies.
The MPC is responsible for the identification, designation, and orbit computation for all moving objects.

All solar system objects discovered by Rubin Observatory are reported to the `Minor Planet Center <https://minorplanetcenter.net/>`_ (MPC).
The MPC has assigned `"observatory code" <https://minorplanetcenter.net/iau/lists/ObsCodesF.html>`_ ``X05`` to the Rubin Observatory.

The PPDB ``mpc_orbits`` table is a daily copy of the `MPC PostgreSQL orbit table <https://data.minorplanetcenter.net/mpcops/documentation/replicated-tables-schema/>`_.
It contains the orbital elements, photometric parameters, fit metadata, and uncertainties for all known Solar System objects. The MPC computes these from the observations of all observatories, not only Rubin's.

The ``mpc_orbits`` table includes the following key columns:

- ``designation``: the unpacked primary provisional designation, identical to ``unpacked_primary_provisional_designation``; it provides a join key to the ``SSObservation`` and ``SSObject`` tables.
- ``epoch_mjd``: the orbit epoch, in Terrestrial Time (TT), not TAI (see :doc:`/products/time_measurements/index`).

The other columns keep the MPC's definitions; see the `MPC replicated-tables schema <https://docs.minorplanetcenter.net/mpc-ops-docs/data-and-services/replicated-tables-schema/>`_.

**Joins:** The ``mpc_orbits`` table can be joined to the :doc:`SSObject <ss_object>` table to obtain Rubin-derived object-level photometry and summary properties (using the ``ssObjectId`` or ``designation``), to the :doc:`SSObservation <ss_observation>` table to obtain MPC-submitted observations (using the ``ssObjectId`` or ``designation``), and to the :doc:`NearbySSO <nearby_sso>` tables to retrieve the nearest predicted known Solar System object per ``DiaSource`` (using ``ssObjectId`` or ``designation``).

**Updates:** The PPDB contains all alerts from roughly September 2025 onwards as well as the accumulated Solar System tables. The ``mpc_orbits`` catalog is ingested daily from the MPC and includes moving object orbits for observations Rubin submits to and are accepted by the MPC as well as discoveries and detections by other contemporaneous programs made during the past 24 hours.


Processing
----------

The MPC orbits catalog is a daily copy of the MPC's orbit catalog; it is used by the :doc:`/processing/moving/index` but not modified.

Tutorials
---------

See the 200-level catalog :doc:`/tutorials/index` for a notebook on the MPC orbits table.
