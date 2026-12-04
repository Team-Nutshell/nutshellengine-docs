getParameter
============

:doc:`/types/Script/index`::getParameter

Returns a :doc:`/module/index` parameter.

Declaration
-----------

.. code-block:: cpp

	template <typename T>
	std::optional<T> getParameter(ModuleInterface* module, const std::string& parameterName);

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
	  - The module to get the parameter from.
	* - parameterName
	  - const `std::string <https://en.cppreference.com/w/cpp/string/basic_string>`_\&
	  - The parameter's name to get the value from.

Returns
-------

The value of the parameter stored in a `std::optional <https://en.cppreference.com/cpp/utility/optional>`_\<T>.

If ``module`` is ``nullptr``, this function returns ``std::nullopt``.

If there is no parameter associated to ``parameterName``, this function returns ``std::nullopt``.

The name and type of the parameter should be found on the :doc:`/module/index`'s documentation.