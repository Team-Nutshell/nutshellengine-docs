setClipboardString
==================

:doc:`/types/WindowModuleInterface/index`::setClipboardString

Sets the clipboard with a string.

Declaration
-----------

.. code-block:: cpp

	virtual void setClipboardString(const std::string& string) = 0;

Parameters
----------

.. list-table::
	:width: 100%
	:header-rows: 1
	:class: code-table

	* - Name
	  - Type
	  - Description
	* - string
	  - const `std::string <https://en.cppreference.com/w/cpp/string/basic_string>`_\&
	  - The string to put into the clipboard.

Returns
-------

None.