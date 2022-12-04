# Welcome to [Object-oriented programming](https://en.wikipedia.org/wiki/Object-oriented_programming)!

## General rules:

* Compile your code with `c++` `-Wall -Wextra -Werror` `-std=c++98` </br>
* Write class names in UpperCamelCase format (CPP is case sensitive) </br>

## Terms: 

### Syntax of Files:
```
.cpp // Source File
``` 
```
.hpp  // Header files
``` 
</br>

### CPP Classes and Objects:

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

#### Accessing Data Members: 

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
#### Member Functions in Classes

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


## Table content

* Links to Project
* Terms
* Ressources
