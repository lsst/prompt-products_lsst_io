.. _catalogs-nearby-sso:

##########
Nearby SSO
##########

.. important::

   Prompt catalogs are not yet available.


Known Solar System objects predicted near each ``DiaSource``, and predictions that matched no ``DiaSource``.

* Schema: `PPDB Nearby SSO table <https://sdm-schemas.lsst.io/ppdb.html#NearbySSO>`_


Access
======

As of Nov 30 2026, the SS tables are accessible via the TAP service.
In early 2027, these tables will become accessible via the Butler (see the `timeline for early science <https://rubinobservatory.org/for-scientists/resources/early-science>`_).

TAP
---

* |nearby_sso_doi|
* Table name: ``NearbySSO``


Description
===========

``NearbySSO`` lists the known Solar System objects predicted to be near Rubin's difference-image detections. It indicates which known object a given ``DiaSource`` *could* be without confirmation that the ``DiaSource`` is that object. Confirmed observations are in the :doc:`SSObservation <ss_observation>` table.

The ``NearbySSO`` table has two kinds or rows:
- **Matched predictions** (``diaSourceId`` set): for each ``DiaSource``, one row per nearest predicted known Solar System object predicted within 5 arcseconds (15 arcseconds for comets and interstellar objects), and
- **Unmatched predictions** (``diaSourceId`` NULL): known objects predicted to fall on a detector of the visit, or within 30 arcseconds of one, that matched no ``DiaSource``. Use these to find non-detections.

To explore how many objects have been positionally matched to ``DiaSource`` detections within a given radius, query ``NearbySSO`` or to search for non-detections of known Solar System objects in prompt processing, query ``NearbySSO`` where ``diaSourceId`` = NULL).

Predictions are computed from the MPC orbits (``mpc_orbits``). Only objects whose predicted position is known to better than 10 arcseconds (1-sigma) are included.

Unlike ``SSObservation`` and ``SSObject``, which contain only MPC-accepted observations, ``NearbySSO`` covers every ``DiaSource`` in the PPDB.

The ``NearbySSO`` table includes:
- ``designation``: the predicted object's unpacked primary provisional designation; always present,
- ``ssObjectId``: the object's identifier in ``SSObject`; NULL if the MPC has not yet accepted any Rubin observation of the object,
- ``ephRa``, ``ephDec``, and ``ephVmag``: predicted position and V magnitude; ``ephRaErr``, ``ephDecErr``, ``ephRa_ephDec_Cov`` provide the position uncertainty,
- ``ephOffset``: distance between the ``DiaSource`` and the predicted position; compare it with the position's uncertainty to judge the likelihood of the match,
- ``diaDistanceRank``: Because a single known moving object predicted position may fall within the association radius for multiple nearby ``DiaSources``, a ``diaDistanceRank`` field is included with the rank of the ``diaSourceId`` -identified source in terms of its closeness to the predicted moving object position, among all ``DiaSources`` of the same visit within the object's matching radius of that prediction.
If the ``diaSourceId`` is the nearest ``DiaSource`` to this prediction, ``diaDistanceRank`` = 1 is set, second nearest is 2, etc, with ties broken by the lower ``diaSourceId``; a rank above 1 means a closer ``DiaSource`` exists, which may belong to another object, while NULL is set for unmatched predictions.

**Joins:** The ``NearbySSO`` table can be joined to the :doc:`SSObject <ss_object>` table to obtain Rubin-derived object-level photometry and summary properties (using the ``ssObjectId`` or ``designation``), to the :doc:`SSObservation <ss_observation>` tables to retrieve Minor Planet Center (MPC)-submitted observations (using ``ssObjectId`` or ``designation``), and to the :doc:`DiaSource <dia_source>` table for matched predictions only (using the ``diaSourceId``).

**Updates:** The PPDB contains all alerts from roughly September 2025 onwards as well as the accumulated Solar System tables. The ``NearbySSO`` catalog is rebuilt daily from all PPDB ``DiaSources``, using the current MPC orbits and designations. Each prediction is computed for its row's ``midpointMjdTai``, which is corrected for the shutter's motion where a correction is available.

Processing
----------

The ``NearbySSO`` catalog is the result of :doc:`/processing/moving/index`.

Tutorials
---------

See the 200-level catalog :doc:`/tutorials/index` for a notebook on the Nearby SSO table.