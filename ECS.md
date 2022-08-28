## Example  

Vin ecs is inspired by a lot of different ecs, mainly bevy ecs and entt.  
Example code, namespace and some other things are omited for simplicity :  

```cpp
struct Position;
struct Velocity;

void MySystem(Query<Position, Velocity> query) {
	for (auto& [pos, vel] : query) {
		pos->x += vel->dx;
		pos->y += vel->dy;
		pos->z += vel->dz;
	}
}

int main() {
	Registry registry{};
	
	Position pos{ 0.0, 1.0, 0.0 };
	Velocity vel{ 1.0, 0.0, 0.0 };
	
	registry.CreateEntity(pos, vel);
	
	registry.Process(MySystem);
}

```

Some other things have to be specified, like memory layout of the registry.  

## Api

> **Class** Registry\<ArchetypeMemoryLayout memlayout\>  

  main class that store entities & components.
- > **template**\<**typename**... Args\>  
  > **EntityId** CreateEntity(Args... args);  
  
    create an entity with provided component. return the id of the new created entity.

- > **void** DeleteEntity(EntityId entityId);  
  
    delete an entity.  

- > **template**\<**typename** RetType, **typename**... Args\>  
  > void Process(RetType(system)(Query<memlayout, Args...>));  
  
    process a system with specified query.  
    ```cpp
    template<ArchetypeMemoryLayout layout>
    void MySystem(Query<layout, Position, Velocity);
    ...
    registry.Process(MySystem);
    ```  

- > **template**\<**typename** RetType, **typename**... Args\>  
  > void Process(RetType(system)(Query<memlayout, EntityId, Args...>));  
  
    process a system with specified query with entityid.

- > **template**\<**typename** T\>  
  > **T\*** GetComponent(EntityId entityId);  
  
    return a ptr to requested component in the entity. nullptr if the component doesn't exists.  

- > **template**\<**typename** T\>  
  > **T\*** AddComponent(EntityId entityId, T component);  
  
    return a ptr to the new added component. if a component of the same type already exists, it is overide.

- > **template**\<**typename** T\>  
  > **void** DeleteComponent(EntityId entityId);  
  
    delete specified component from the entity.    
