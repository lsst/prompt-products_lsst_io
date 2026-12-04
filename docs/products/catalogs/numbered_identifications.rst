.. _catalogs-numbered-identifications:

########################
Numbered identifications
########################

The numbered identifications catalog produced by the `Minor Planet Center <https://minorplanetcenter.net/>`_ (MPC).

* Schema: `PPDB Numbered identifications table <https://sdm-schemas.lsst.io/ppdb.html#numbered_identifications>`_

Access
======

As of Nov 30 2026, the SS tables are accessible via the TAP service.
In early 2027, these tables will become accessible via the Butler (see the `timeline for early science <https://rubinobservatory.org/for-scientists/resources/early-science>`_).


TAP
---

* *Citation*: This table is a daily copy from the MPC. See the MPC FAQ `How do I credit the MPC in my publication? <https://docs.minorplanetcenter.net/mpc-ops-docs/faqs/#faq-credit-mpc>`_
* Table name: ``numbered_identifications``


Description
===========

The `Minor Planet Center <https://minorplanetcenter.net/>`_ (MPC) is the single worldwide location for receipt and distribution of positional measurements of small bodies.
The MPC is responsible for the identification, designation, and orbit computation for all moving objects.

All solar system objects discovered by Rubin Observatory with LSSTCam are reported to the `Minor Planet Center <https://minorplanetcenter.net/>`_ (MPC).
The MPC has assigned `"observatory code" <https://minorplanetcenter.net/iau/lists/ObsCodesF.html>`_ ``X05`` to the Rubin Observatory.

The ``numbered_identifications`` table is a daily copy of the `Minor Planet Center PostgreSQL database <https://data.minorplanetcenter.net/mpcops/documentation/replicated-tables-schema/>`_ table of numbered objects.
It connects an object's permanent number to its primary provisional designation; the ``iau_designation``, ``iau_name``, ``naming_credit`` columns are present, but are not currently populated in the MPC's replicated table.
This table is useful for translating between permanent numbers and the provisional designations used by the Rubin Solar System tables.

The columns keep the MPC's definitions; see  the `MPC replicated-tables schema <https://docs.minorplanetcenter.net/mpc-ops-docs/data-and-services/replicated-tables-schema/>`_.

**Joins:** The ``numbered_identifications`` table can be joined to:
- the :doc:`mpc_orbits <mpc_orbits>` table to obtain Minor Planet Center (MPC)-derived orbital parameters (using the identical ``designation`` or ``unpacked_primary_provisional_designation``),
- the :doc:`SSObject <ss_object>` table to obtain Rubin-derived object-level photometry and summary properties (using the ``ssObjectId`` or ``designation``),
- the :doc:`SSObservation <ss_observation>` table to obtain MPC-submitted observations (using the ``ssObjectId`` or ``designation``), and
- the :doc:`NearbySSO <nearby_sso>` tables to retrieve the nearest predicted known Solar System object per ``DiaSource`` (using ``ssObjectId`` or ``designation``).

**Updates:** The ``numbered_identifications`` catalog is ingested daily from the MPC and reflects the MPC's current moving object numbering.


Processing
----------

The numbered identifications catalog is a daily copy of the MPC's catalog; it is used by the :doc:`/processing/moving/index` but not modified.

Tutorials
---------

See the 200-level catalog :doc:`/tutorials/index` for a notebook on the Numbered identifications table.
