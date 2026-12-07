Random
======

:doc:`/types/Random/index`::Random

Constructs a Random object.

Declaration
-----------

.. code-block:: cpp

	Random();

Parameters
----------

None.

Returns
-------

A :doc:`/types/Random/index` object with a random seed.

====

Declaration
-----------

.. code-block:: cpp

	Random(uint32_t seed);

Parameters
----------

.. list-table::
	:width: 100%
	:header-rows: 1
	:class: code-table

	* - Name
	  - Type
	  - Description
	* - seed
	  - uint32_t
	  - The seed of the random generator.

Returns
-------

A :doc:`/types/Random/index` object with a set seed.