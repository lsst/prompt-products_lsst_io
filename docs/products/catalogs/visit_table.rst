.. _visit-table:

############################
Visit metadata (coming soon)
############################

.. important::

   The visit metadata catalog is not yet available.


Observation metadata for individual visits and detectors (e.g., date, time, band, PSF, zeropoint).

|visit_doi|


Access
======

**The visit metadata catalog is not yet accessible.**

TAP
---

* Table name: ``TBD``
* Schema: TBD


Butler
------

* Dataset type: TBD
* Format: Parquet


Description
===========

A "detector" is one of the 189 CCDs (charge-coupled devices) that make up LSSTCam.
A "visit" is an observation in a single filter, obtained at a given time and sky coordinate.
A "detector visit" refers to an observation with a single detector as the reference for the observational metadata (e.g., airmass, seeing).

This table includes image characterization information measured from the image, including things such as the PSF size, sky background, and image zeropoint.

Tutorials
---------

Coming soon.