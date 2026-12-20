getClipboardString
==================

:doc:`/types/WindowModuleInterface/index`::getClipboardString

Returns the string contained in the clipboard.

Declaration
-----------

.. code-block:: cpp

	virtual std::string getClipboardString() = 0;

Parameters
----------

None.

Returns
-------

The string contained in the clipboard. If the clipboard contains no string, an empty string is returned.