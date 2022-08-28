# ECS  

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

> **Class** Registry\<ArchetypeMemoryLayout\>  

  main class that store entities & components.
- > **template**\<**typename**... Args\>  
  > **EntityId** CreateEntity(Args... args);  
  
    create an entity with provided component. return the id of the new created entity.

- > **void** DeleteEntity(EntityId entityId);  
  
    delete an entity.