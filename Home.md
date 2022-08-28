## How to start  
You have to create your apllication (derived from Vin::Application) and define two function for creation and destruction.  
You can then add module, etc..  
  
example :  
```cpp
class TestApp : public Vin::Application {};

Vin::Application* Vin::CreateApp() {
	Vin::Logger::AddDefaultLogOutputStream();

	Vin::ApplicationInfo info{};

	info.name = "Application test";

	return new App{ info };
}

void Vin::DestroyApp(Vin::Application* app) {
	delete app;
}
```
