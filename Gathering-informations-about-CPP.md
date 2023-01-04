 
# Guidelines 

## File's syntax:
`.cpp // Source File` 
</br>
`.hpp  // Header files` 
</br>

# Keywords

## `virtual`

In object-oriented programming, a class is a blueprint for creating objects. It defines the data and behavior that objects of that class will have. A class can also be derived from another class, in which case it is called a derived class or a subclass. The class from which the derived class is derived is called the base class or the superclass.

A virtual function is a member function of a class that can be redefined in derived classes. The virtual keyword is used to indicate that a function is virtual. When a virtual function is called through a reference or a pointer to an object of a derived class, the function implementation called is the one defined in the derived class, rather than the one defined in the base class.

<details>	
  <summary><b> ↪️ Example  </b></summary>
  <br />

Here's an example to illustrate this concept:

```CPP
class Animal {
 public:
  virtual void makeSound() {
    cout << "Some generic animal sound" << endl;
  }
};

class Dog : public Animal {
 public:
  void makeSound() {
    cout << "Woof!" << endl;
  }
};

int main() {
  Animal animal;
  animal.makeSound();  // Outputs "Some generic animal sound"

  Animal* animal_ptr = new Dog;
  animal_ptr->makeSound();  // Outputs "Woof!"
  return 0;
}
```
In this example, makeSound is defined in the base class Animal as a virtual function. It is then overridden in the derived class Dog. When we call makeSound on an object of type Animal, the version of the function defined in the Animal class is called. However, when we call makeSound on a pointer to a Dog object, the version of the function defined in the Dog class is called. This is because the function is virtual, and the implementation called is determined at runtime based on the type of the object for which the function is called.
</details>

## `Class`

### member data, member fonction, constructor, destructor

```
class ObjectName 
```
 A class in C++ is the building block that leads to Object-Oriented programming. It is a user-defined data type, which holds its own data members and member functions, which can be accessed and used by creating an instance of that class. A C++ class is like a blueprint for an object.
 
``` CPP
class ClassName {
// Access specifier = can be private, public, or protected
private:
public:
// Data members = Variables to be used
	int i;
	std::string str;
	...
// Member Functions(){} =Methods to access data members
	void example(std::string str);
	...
};
```
Declaring Objects: When a class is defined, only the specification for the object is defined; no memory or storage is allocated. To use the data and access functions defined in the class, you need to create objects.

``` CPP
int main() {
> className ObjectName;
};
```

<details>	
  <summary><b> 🔽 Accessing Data Members:   </b></summary>
  <br />

`public` data members, like variables or fonctions, can be accessed using the dot `.`

``` CPP
// C++ program to demonstrate accessing of data members
#include <bits/stdc++.h>
using namespace std;
class Geeks {
	// Access specifier
public:
	// Data Members
	string geekname;
	// Member Functions()
	void printname() { cout << "Geekname is:" << geekname; }
};
int main()
{
	// Declare an object of class geeks
	Geeks obj1;
	// accessing data member
	obj1.geekname = "0xlow";
	// accessing member function
	obj1.printname();
	return 0;
}
```
</details>

<details>	
  <summary><b> 🔽 Member Functions in Classes?  </b></summary>
  <br />
There are 2 ways to define a member function:

* Inside class definition
* Outside class definition

To define a member function outside the class definition we have to use the scope resolution :: operator along with class name and function name. 

``` CPP
// C++ program to demonstrate function
// declaration outside class

#include <bits/stdc++.h>
using namespace std;
class Geeks
{
	public:
	string geekname;
	int id;
	
	// printname is not defined inside class definition
	void printname();
	
	// printid is defined inside class definition
	void printid()
	{
		cout <<"Geek id is: "<<id;
	}
};

// Definition of printname using scope resolution operator ::
void Geeks::printname()
{
	cout <<"Geekname is: "<<geekname;
}
int main() {
	
	Geeks obj1;
	obj1.geekname = "xyz";
	obj1.id=15;
	
	// call printname()
	obj1.printname();
	cout << endl;
	
	// call printid()
	obj1.printid();
	return 0;
}
```
</details>

<details>	
  <summary><b> 🔽 Constructors ?  </b></summary>
  <br />

Constructors are special class members which are called by the compiler every time an object of that class is instantiated. Constructors have the same name as the class and may be defined inside or outside the class definition. There are 3 types of constructors:

* [Default constructors](https://www.geeksforgeeks.org/constructors-c/)
* Parameterized constructors
* [Copy constructors](https://www.geeksforgeeks.org/copy-constructor-in-cpp/)

```CPP
// C++ program to demonstrate constructors

#include <bits/stdc++.h>
using namespace std;
class Geeks
{
	public:
	int id;
	
	//Default Constructor
	Geeks()
	{
		cout << "Default Constructor called" << endl;
		id=-1;
	}
	
	//Parameterized Constructor
	Geeks(int x)
	{
		cout <<"Parameterized Constructor called "<< endl;
		id=x;
	}
};
int main() {
	
	// obj1 will call Default Constructor
	Geeks obj1;
	cout <<"Geek id is: "<<obj1.id << endl;
	
	// obj2 will call Parameterized Constructor
	Geeks obj2(21);
	cout <<"Geek id is: " <<obj2.id << endl;
	return 0;
}
```
Output:

```
Default Constructor called
Geek id is: -1
Parameterized Constructor called
Geek id is: 21
```

A Copy Constructor creates a new object, which is exact copy of the existing object. The compiler provides a default Copy Constructor to all the classes. Syntax:

```CPP
class-name (class-name &){}
```

</details>

<details>	
  <summary><b> 🔽 Destructors ?  </b></summary>
  <br />

Destructor is another special member function that is called by the compiler when the scope of the object ends. 

</details>
---

|  Link to ressources from web|
|:-|
| [Constructor](https://www.geeksforgeeks.org/constructors-c/) |
| [Destructor](https://www.geeksforgeeks.org/destructors-c/) |
| [private, public, protected: Access Modifiers](https://www.geeksforgeeks.org/access-modifiers-in-c/) |