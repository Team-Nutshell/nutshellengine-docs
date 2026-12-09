getPhysicsRenderStates
======================

:doc:`/types/Script/index`::getPhysicsRenderStates

Returns the entities render states.

Declaration
-----------

.. code-block:: cpp

	virtual std::unordered_map<Entity, PhysicsRenderState> getPhysicsRenderStates() = 0;

Parameters
----------

None.

Returns
-------

An `std::unordered_map <https://en.cppreference.com/cpp/container/unordered_map>`_ of an `std::pair <https://en.cppreference.com/w/cpp/utility/pair>`_ of :doc:`/entity_component_system/entity/index` and :doc:`/types/PhysicsRenderState/index` containing all Entities with a non-static :doc:`/types/Rigidbody/index` with ``interpolateRender`` set to ``true``.