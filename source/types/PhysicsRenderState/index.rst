PhysicsRenderState
==================

Variables
---------

.. list-table::
	:width: 100%
	:header-rows: 1
	:class: code-table

	* - Name
	  - Type
	  - Description
	* - position
	  - :doc:`/types/Math/index`::vec3
	  - The position to render the :doc:`/entity_component_system/entity/index` with.
	* - rotation
	  - :doc:`/types/Math/index`::quat
	  - The rotation to render the :doc:`/entity_component_system/entity/index` with.

Notes
-----

A physics render state is a position and a rotation a specific :doc:`/entity_component_system/entity/index` can be rendered with. It is returned by the :doc:`/module/physics_module/index`'s :doc:`/types/PhysicsModuleInterface/getRenderStates/index` function, associated to the :doc:`/entity_component_system/entity/index` it corresponds to.