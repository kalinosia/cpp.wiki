## main.cpp
### FUNCTION IN ONE / THIS FILE:
```
------------------------------- libraries and attachments --- 
#include<iostream>
--------------------------------- namespace or not-----------
using namespace std;
--------------------------------- function or not------------
string ask() { //not void ! because return name (string)  
	string name;
	cout << "Your name is : " << flush;
	cin >> name;
	//co_return name;
	return name;
}
void yourName(string name) {
	cout << "Your name is " << endl;
	for (int i = 0; i < name.size(); i++) {
		cout << name[i] << endl;
	}
}
----------------------------------- main loop (...) ------
int main() {

	string user = ask();
	yourName(user); 
	cout << "function sizeof: " << sizeof(user) << " function .size(): " << user.size() << endl;
	
        return 0;
}

```
### IF FUNCTION BELOW MAIN DECLARATION BEFORE
Better to read that file 

```
------------------------------- libraries and attachments --- 
#include<iostream>
--------------------------------- namespace or not-----------
using namespace std;
------------------------------ function declaration or not---
string ask(); //only declaration here
void yourName(string name);
---------------------------------- main loop ----------------
int main() {

	string user = ask();
	yourName(user); 
	cout << "function sizeof: " << sizeof(user) << " function .size(): " << user.size() << endl;
	
        return 0;
}
--------------------------------------------- function or not --------------
string ask() { //not void ! because return name (string)  
	string name;
	cout << "Your name is : " << flush;
	cin >> name;
	//co_return name;
	return name;
}
void yourName(string name) {
	cout << "Your name is " << endl;
	for (int i = 0; i < name.size(); i++) {
		cout << name[i] << endl;
	}
```
### OR ONLY USE FUNCTION FROM OTHER FILE (header.h.....)
## headers.h (for example Cat.h)
```
class Cat {            // class declaration all qualities  and function 
private:              //PRIVATE don't use in main..., use in function(...)
	bool hungry;
public:
	bool happy;
	void speak();
	void jump();

	void feed();
	void hunger();

	Cat(); //CONSTRUCTOR
	~Cat(); //DESTRUCTOR
};
```


## second.cpp (for example Cat.cpp)

```
#include <iostream>
#include "headers.h"  //Class declaration (Cat.h)

using namespace std;

Cat::Cat() { //CONSTRUCTOR
	cout << "Cat created." << endl;
}
Cat::~Cat() {//DESTRUCTOR
	cout << "destroy cat" << endl;
}


void Cat::jump() {        //Function Class :: function_name(){ TODO; }
 	cout << "Jumping to top of bookcase" << endl;
}

void Cat::speak() {
	if (happy) {
		cout << "Meouwww!!!" << endl;
	}
	else {
  		cout << "Grrry!!!" << endl;
	}
}
void Cat::feed() {
 	hungry = false; //private hungry
}
```
## main.cpp
### When you have more files
```
#include <iostream> //libraries <...>
#include "headers.h" // files from our project "..."

using namespace std;

int main() {

	Cat cat3; //Class example_name;
	cat3.happy = true;
	cat3.feed();
	cat3.speak();
	cat3.jump();
	
        return 0;
}
```
Better? 👍 