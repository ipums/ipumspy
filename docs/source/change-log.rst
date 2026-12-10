:orphan: Supress Sphinx warning about this file not being in any toctree

.. ipumspy version history

Change Log
==========

All noteable changes to this project are documented on this page.
This project adheres to `Semantic Versioning`_.

.. _Semantic Versioning: http://semver.org/


0.10.1
------
2026-12-10

* Security patch for ``pyarrow`` (Broccoli 2 Shell).

0.10.0
------
2026-11-19

* Deprecations

  * ``fixed_width`` is now a deprecated ``data_format`` for IPUMS NHGIS extracts and will raise an error in future versions. Users should request data format ``csv_with_control_files`` to get stats package syntax files.

* New Features

  * :py:class:`~ipumspy.api.metadata.IhgisDataTableMetadata` now has a ``topics`` attribute. 
  * IHGIS ``topics`` can now be retrieved with the :py:meth:`~ipumspy.api.IpumsApiClient.get_metadata_catalog()`

* Bug Fixes

  * An error was fixed in which user-created :py:class:`~ipumspy.api.extract.TimeUseVariable` names were not case-sensitive; User-created :py:class:`~ipumspy.api.extract.TimeUseVariable` names must match the case used when the variable was created.

0.9.0
-----
2026-10-14

* Breaking Changes

  * Python 3.11 or newer is now required.

* Compatibility

  * Explicitly allow Python 3.14 and 3.15, including PyArrow releases with Python 3.15 wheels.
  * Allow pandas 3 while retaining support for pandas 2.2.3 and newer.

* Development

  * Migrate packaging, dependency management, CI, and documentation builds from Poetry to uv.
  * Replace Black with the Ruff formatter in development, CI, and pre-commit.
  * Replace isort with Ruff import sorting while preserving existing import order.

0.8.2
-----
2026-04-27

* Bug Fixes

  * An error was corrected in :py:meth:`~ipumspy.readers.read_hierarchical_microdata()` that was causing ``ValueError``s when the ``as_dict`` keyword argument was set to ``False``.

0.8.1
-----
2026-04-23

* Bug Fixes

  * ``ipumspy`` now accomodates a re-rodering of record types in the ``fileStr`` section of the DDI created by the IPUMS extract system.
  * The building of extract requests for IPUMS MTUS and AHTUS now correctly accounts for the fact that ``attach_characteristics`` is not a supported feature on these data collections.

0.8.0
-----
2026-04-13

* New Features

  * Support for IPUMS DHS extract API

* Breaking Changes

  * Dropped support for Python 3.9

0.7.0
-----
2025-06-09

* New Features

  * Support for IPUMS IHGIS extract API, including

    * Support for IPUMS IHGIS has been added to :py:class:`~ipumspy.api.extract.AggregateDataExtract`
    * :py:class:`~ipumspy.api.extract.IhgisDataset` added for use when constructing IPUMS IHGIS extract requests.
  
  * Support for IPUMS IHGIS metadata API, including

    * :py:class:`~ipumspy.api.metadata.IhgisDatasetMetadata`
    * :py:class:`~ipumspy.api.metadata.IhgisDataTableMetadata`

  * Support for the Monetary Value Adjustment feature on select variables from IPUMS USA and IPUMS CPS

* Breaking Changes

  * :py:class:`~ipumspy.api.extract.Dataset` has been renamed :py:class:`~ipumspy.api.extract.NhgisDataset`
  * :py:class:`~ipumspy.api.metadata.DatasetMetadata` has been renamed :py:class:`~ipumspy.api.metadata.NhgisDatasetMetadata`
  * :py:class:`~ipumspy.api.metadata.DataTableMetadata` has been renamed :py:class:`~ipumspy.api.metadata.NhgisDatasetMetadata`

0.6.2
-----
2025-04-18

* A typo that was preventing IPUMS MEPS extracts from downloading was corrected. 


0.6.1
-----
2025-02-25

* The IPUMS API now supports geographic extent selection for NHGIS time series tables.
  Accordingly, a ``geographic_instances`` attribute has been added to the 
  :py:class:`~ipumspy.api.metadata.TimeSeriesTableMetadata` class to store retrieved
  geographic extent metadata for a given time series table.

0.6.0
-----
2025-01-21

* New Features

  * Support for IPUMS NHGIS extract API, including

    * :py:class:`~ipumspy.api.extract.AggregateDataExtract` class has been added to support IPUMS NHGIS extracts
    * :py:class:`~ipumspy.api.extract.Dataset`, :py:class:`~ipumspy.api.extract.TimeSeriesTable`, and 
      :py:class:`~ipumspy.api.extract.Shapefile` classes have been added for use when constructing IPUMS NHGIS extract requests.
    * Support for downloading IPUMS NHGIS supplemental datasets via API
  
  * Support for IPUMS NHGIS metadata API, including

    * :py:meth:`~ipumspy.api.IpumsApiClient.get_metadata()` method to request IPUMS NHGIS metadata from the IPUMS API
    * :py:class:`~ipumspy.api.metadata.DatasetMetadata`, :py:class:`~ipumspy.api.metadata.TimeSeriesTableMetadata`, and :py:class:`~ipumspy.api.metadata.DataTableMetadata` classes to request and store metadata for different types of IPUMS NHGIS data
    * :py:meth:`~ipumspy.api.IpumsApiClient.get_metadata_catalog()` generator to retrieve an inventory for a given type of metadata resource.

  * Added :py:class:`~ipumspy.api.exceptions.IpumsApiRateLimitException` for requests that exceed the IPUMS API rate limit.

* Bug Fixes

  * Fixed bug in ``initial_wait_time`` argument that prevented the use of ``submit-and-download`` command via the command line interface

* The minimum supported Python version is now 3.9

0.5.1
-----
2024-07-01

* Bug Fixes

  * Pinned a minimum required version for ``numpy`` to avoid v2.0.0 incompatability with earlier versions of ``pandas`` when installing with pip.

0.5.0
-----
2024-06-27

* Breaking Changes

  * ``UsaExtract``, ``CpsExtract``, and ``IpumsiExtract`` have been consolidated into a single :py:class:`~ipumspy.api.extract.MicrodataExtract` class that requires an IPUMS collection id as its first positional argument.

* New Features

  * Support for new IPUMS API features added in the `Version 2, May 2024 Update <https://developer.ipums.org/docs/v2/apiprogram/changelog/>`_.

    * Added :py:class:`~ipumspy.api.extract.TimeUseVariable` to support adding IPUMS ATUS, AHTUS, and MTUS time use variables to extracts
    * ``sample_members`` is now a valid key word argument in :py:class:`~ipumspy.api.extract.MicrodataExtract` for IPUMS ATUS extracts to request non-respondents and household members of respondents be included in an IPUMS ATUS extract
    * Rectangular on activity (``{"rectangular": {"on": "A"}}``) is now a supported data structure for IPUMS ATUS, AHTUS, and MTUS data collections
    * Rectangular on round (``{"rectangular": {"on": "R"}}``) is now a supported data structure for IPUMS MEPS
    * Rectangular on injury (``{"rectangular": {"on": "I"}}``) is now a supported data structure for IPUMS NHIS
    * Household-only extracts (``{"householdOnly": {}``) is now a supported data structure for IPUMS USA

* Bug Fixes

  * An off-by-one error that was causing variables read using the :py:meth:`~ipumspy.noextract.read_noextract_codebook()` method to be one digit too wide has bee fixed.
  * :py:meth:`~ipumspy.readers.read_microdata()` and :py:meth:`~ipumspy.readers.read_hierarchical_microdata()` now handle floating point data in IPUMS extract files correctly.
  * :py:meth:`~ipumspy.api.extract.define_extract_from_json()` and :py:meth:`~ipumspy.api.extract.extract_from_dict()` now correctly read the keyword argument elements of the extract definition dictionaries rather than using default values.
  * If a list containing both string variable names or time use variable names and :py:class:`~ipumspy.api.Variable` or :py:class:`~ipumspy.api.TimeUseVariable` objects, a TypeError is raised.

0.4.1
-----
2023-08-08

* Bug Fixes

  * Updated the minimum required version for pyYAML

0.4.0
-----
2023-06-24

* Bug Fixes

  * A bug was fixed in :py:meth:`~ipumspy.readers.read_hierarchical_microdata()` that was causing data files to be read incompletely. 

* New Features
  
  * New methods :py:meth:`~ipumspy.noextract.download_noextract_data()` and :py:meth:`~ipumspy.noextract.read_noextract_codebook()` were added to support working with `IPUMS YRBSS <https://www.ipums.org/projects/ipums-yrbss>`__ and `IPUMS NYTS <https://www.ipums.org/projects/ipums-nyts>`__ data collections.

0.3.0
-----
2023-04-08

* Breaking Changes
  
  * This release marks the beginning of support for IPUMS API version 2 and ipumspy no longer supports requests to version 1 or version beta of the IPUMS API. This means that extract definitions created and saved to files using previous versions of ipumspy can no longer be submitted as-is to the IPUMS API using this library! These definitions can be modified for use with v0.3.0 of ipumspy and IPUMS API version 2 by changing the ``data_format`` key to ``dataFormat`` and the ``data_structure`` key to ``dataStructure``. More information on `versioning of the IPUMS API <https://developer.ipums.org/docs/apiprogram/versioning/>`_ and `breaking changes in version 2 <https://developer.ipums.org/docs/apiprogram/changelog/>`_ can be found at the IPUMS developer portal.
  * The ``resubmit_purged_extract()`` method has been removed; use :py:meth:`~ipumspy.api.IpumsApiClient.submit_extract()` instead.
  * The ``extract_was_purged()`` method has been renamed to :py:meth:`~ipumspy.api.IpumsApiClient.extract_is_expired()`.
  * The ``CollectionInformation`` class has been removed. To retrieve information about available samples in a collection, use :py:meth:`~ipumspy.api.IpumsApiClient.get_all_sample_info()`
  * The ``define_extract_from_ddi()`` method has been removed.
  * The ``retrieve_previous_extracts()`` method has been renamed to :py:meth:`~ipumspy.api.IpumsApiClient.get_previous_extracts()`

* New Features

  * Support for IPUMS API version 2 features!

    * Added :py:meth:`~ipumspy.api.BaseExtract.attach_characteristics()`
    * Added :py:meth:`~ipumspy.api.BaseExtract.select_cases()`
    * Added :py:meth:`~ipumspy.api.BaseExtract.add_data_quality_flags()`
    * Added optional ``data_quality_flags`` keyword argument to IPUMS extract classes to include all available data quality flags for variables in the extract
    * Added optional ``select_case_who`` keyword argument to IPUMS extract classes to specify that the extract should include all individuals in households that contain a person with the specified :py:meth:`~ipumspy.api.BaseExtract.select_cases()` characteristics.
    * Added support for requesting hierarchical extracts: ``{"hierarchical": {}}`` is now an acceptable value for ``data_structure``
    * Added :py:class:`~ipumspy.api.extract.IpumsiExtract` class to support IPUMS International extract requests
    * Added :py:meth:`~ipumspy.api.IpumsApiClient.get_extract_history()` generator to allow for perusal of extract histories

  * Added :py:meth:`~ipumspy.api.IpumsApiClient.get_extract_by_id()` which creates a new (unsubmited) extract object from an IPUMS collection a previously submitted extract id number
  * Added support for reading hierarchical extract files in :py:meth:`~ipumspy.readers.read_hierarchical_microdata()`

* Bug Fixes

  * The ``subset`` argument for :py:meth:`~ipumspy.readers.read_microdata()` now functions correctly.

0.2.2-alpha.1
-------------
2023-03-06

* New minimum python version: Python 3.8
* Officially support Python 3.11

0.2.2-alpha
-----------
2023-01-31

* Officially support Python 3.10

0.2.1
-----
2022-05-23

* Update requirement to beautifulsoup4 instead of bs4

0.2.0
-----
2022-05-20

* New minimum python version: Python 3.7.1 
* Added support for IPUMS CPS extracts with :py:class:`~ipumspy.api.extract.CpsExtract`
* Added :py:class:`~ipumspy.utilities.CollectionInformation` class to access collection-level information about IPUMS data.
* Added ability to download Stata, SPSS, SAS, and R command files with data files :py:meth:`~ipumspy.api.IpumsApiClient.download_extract()`.
* Added :py:meth:`~ipumspy.api.extract.extract_to_dict()` and :py:meth:`~ipumspy.api.extract.extract_from_dict()` method to enable easy exporting of extract objects to dictionary objects and creation of extract objects from dictionaries.
* Added :py:meth:`~ipumspy.api.extract.define_extract_from_ddi()` method to re-create an IPUMS extract object from a DDI codebook.
* Added convenience method :py:meth:`~ipumspy.api.extract.save_extract_as_json()` to save IPUMS extract definition to json file.
* Added convenience method :py:meth:`~ipumspy.api.extract.define_extract_from_json()` to read an IPUMS extract definition from a json file.
* Added :py:meth:`~ipumspy.api.exceptions.IpumsExtractNotSubmitted` exception. This will be raised when attempting to retrieve an extract id or download link from a extract that has not been submitted to the IPUMS extract engine.
* Added :py:meth:`~ipumspy.ddi.Codebook.get_all_types()` method to access all types of ddi codebook variables in an easy way.
* Added parameter `string_pyarrow` to :py:meth:`~ipumspy.ddi.Codebook.get_all_types()` method. If this parameter is set to True and used in conjunction
  with parameter `type_format="pandas_type"` or `type_format="pandas_type_efficient"`, then the string column dtype (pandas.StringDtype()) is overriden with pandas.StringDtype(storage="pyarrow"). Useful for
  users who want to convert an IPUMS extract in csv format to parquet format.
  The dictionary returned by this method can then be used in the dtype argument of :py:meth:`~ipumspy.readers.read_microdata()` or :py:meth:`~ipumspy.readers.read_microdata_chunked()`.
* Added :py:meth:`~ipumspy.ddi.VariableDescription.pandas_type_efficient`. This type format is more efficient than `pandas_type`
  and is a sort of mix between `pandas_type` and `numpy_type`. Integer and float variables are coded as `numpy.float64`, string as `pandas.StringDtype()`.

0.1.0
-----
2021-11-30

* This is the initial version of ipumspy.
