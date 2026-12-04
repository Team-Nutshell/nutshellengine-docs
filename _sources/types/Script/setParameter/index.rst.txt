setParameter
============

:doc:`/types/Script/index`::setParameter

Sets a :doc:`/module/index` parameter value.

Declaration
-----------

.. code-block:: cpp

	template <typename T>
	void setParameter(ModuleInterface* module, const std::string& parameterName, T value);

Parameters
----------

.. list-table::
	:width: 100%
	:header-rows: 1
	:class: code-table

	* - Name
	  - Type
	  - Description
	* - module
	  - :doc:`/types/ModuleInterface/index`\*
	  - The module to set the parameter of.
	* - parameterName
	  - const `std::string <https://en.cppreference.com/w/cpp/string/basic_string>`_\&
	  - The parameter's name to set the value of.
	* - value
	  - T
	  - The value of the parameter to set.

Returns
-------

None.

Notes
-----

If ``module`` is ``nullptr``, this function has no effect.

If there is no parameter associated to ``parameterName``, this function has no effect.

The name and type of ``value`` should be found on the :doc:`/module/index`'s documentation.