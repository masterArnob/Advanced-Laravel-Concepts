## Tight Coupling: 2 classes are directly depend on each other
```php
class Dog
{
    public function sound(){
        return 'dog sound';
    }
}

class Trainer
{
    public function trainDog(){
        $dog = new Dog();
        return $dog->sound;
    }
}
```
**Problem: this is tightly coupled because trainner can only train dogs. **


## Dependency Injection / Loose Coupling: Classes depends on interface
```php
interface AnimalInterface
{
    public function sound();
}

class Dog implements AnimalInterface
{
    public function sound(){
        return 'dog sound';
    }
}

class Cat implements AnimalInterface
{
    public function sound(){
        return 'cat sound';
    }
}

class Trainer
{
    protected $animal
    public function __construct(AnimalInterface $animal){
        $this->animal = $animal;
    }
    public function train(){
        return $this->animal->sound();
    }
}

$dog = new Dog();
$cat = new Cat();
$dog_trainner = new Trainer($dog);
$cat_trainner = new Trainer($cat);
```
**Trainer can train any animal without changing its code.**

## Dependency Resolve?
## Circular Dependency?
## Laravel app() method: 
**app() helper method is a shortcut to interact with Laravel's Service Container**


## Laravel Service Container: A storage box where Laravel keeps instructions for creating objects.
## Laravel Service Provider: A Service Provider is a file where we put all the bindings.
```php
app()->bind(Animal::class, Dog::class);
```
**Laravel, whenever someone needs Animal, create a Dog.**

**app(): is a helper function that give access to Laravel’s Service Container.**

## Laravel 12 Lifecycle:
```php
User 
  ↓
HTTP Request
  ↓
public/index.php
  ↓
Loads (Composer Autoload + bootstrap/app.php)
  ↓
app/Http/Kernel.php (HTTP Kernel)
  ↓
Loads service provider
  ↓
Request sent to Router
  ↓
Router processes the request (finds the route)
  ↓
Route Middleware runs
  ↓
Controller / Route Action executes
  ↓
Response generated
  ↓
Response sent back through Kernel
  ↓
Back to public/index.php (final response)
  ↓
Browser receives and displays output
```

