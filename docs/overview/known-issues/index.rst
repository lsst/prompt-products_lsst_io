############
Known issues
############

.. important::

   Rubin Observatory is still in an early operations phase.


Descriptions of known issues with the processing, data, or metadata, and recommended mitigation strategies.

The number of DIA sources per DIA object
========================================

In the PPDB, the column ``nDiaSources`` in the ``DiaObject`` table represents the number of DIA sources in the alert light curve, not the number of rows in the ``DiaSource`` table that are associated with the DIA object.
In other words, a tally of all rows of the ``DiaSource`` table with a given ``diaObjectId`` will usually, but not always, match the ``nDiaSources`` column for that DIA object.
This is a known issue due to some duplication of DIA sources.