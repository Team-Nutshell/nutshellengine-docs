operator()
==========

:doc:`/types/Random/index`::operator()

Returns a random number.

Declaration
-----------

.. code-block:: cpp

	T operator()();

Parameters
----------

None.

Returns
-------

A random number of type ``T``.

====

Declaration
-----------

.. code-block:: cpp

	T operator()(T min, T max);

Parameters
----------

.. list-table::
	:width: 100%
	:header-rows: 1
	:class: code-table

	* - Name
	  - Type
	  - Description
	* - min
	  - T
	  - The minimum number to generate.
	* - max
	  - T
	  - The maximum number to generate.

Returns
-------

A random number of type ``T`` between ``min`` and ``max`` (included).