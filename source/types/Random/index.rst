Random
======

Random is a class to randomly generate numbers.

Functions
---------

.. list-table::
	:width: 100%
	:header-rows: 1
	:class: code-table

	* - Name
	  - Description
	* - :doc:`/types/Random/constructor/index`
	  - Constructs a Random object.
	* - :doc:`/types/Random/operator_call/index`
	  - Returns a random number.
	* - :doc:`/types/Random/setSeed/index`
	  - Sets the seed.
	* - :doc:`/types/Random/getSeed/index`
	  - Returns the seed.

Notes
-----

Random is a templated class that should be a numerical type.

For example, to generate two random integers between 1 and 10:

.. code-block:: cpp

	Random<int> random;
	random(1, 10);
	random(1, 10);

Or 2 random floats between 1.0 and 10.0:

.. code-block:: cpp

	Random<float> random;
	random(1.0f, 10.0f);
	random(1.0f, 10.0f);

.. toctree::
	:hidden:

	./constructor/index.rst
	./operator_call/index.rst
	./setSeed/index.rst
	./getSeed/index.rst