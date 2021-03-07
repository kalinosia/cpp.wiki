
### Copy constructor
```
class Animal{
private:
    string name;
public:
    Animal() { cout << "Animal created. Constructor." << endl; }
    Animal(const Animal& other) :name(other.name) { cout << "Animal created by coping. Copy constr." << endl; }
                                                           //Can use: other.speak(); only if speak is const
    void setName(string nameSet) {this->name=nameSet;};
    void speak() const { cout << "My name is: " << name << endl; } //const prevent name="Julian";
    
    ~Animal(){ cout<<"Destructor"<<endl;} //Destructor
}

int main(){
    Animal dog;
    dog.setName("Bobby");
    dog.speak();
 
    Animal cat = dog; //COPY
    cat.speak();

    Animal mouse(cat); //COPY
}
``` 
### new AND delete
```
    Animal *pCat = new Animal();
    //pCat.setName("Mark"); ERROR
    //*pCat.setName("Mark"); ERROR
    (*pCat).setName("Mark"); //Work but not pretty
    pCat->setName("Bob"); //That it's work! ###pointer->function###
    cout<<sizeof(pCat)<<endl; // always pointer = 8
    delete pCat; //ALWAYS delete if new !!! easy see because without this destructor not work
```

### Create animal function
```
class Animal {
private:
	string name;

public:
	Animal() { cout << "Animal created. Constructor." << endl; }//not have that one when copy animal2
	Animal(const Animal& other) :name(other.name) {  cout << "Animal created by coping. Copy constr." << endl; }
	void setName(string name_set) { this->name = name_set;  };
	void speak() const { cout << "My name is: " << name << endl; }
	~Animal(){cout<<"Destructor"<<endl;}
};

Animal *createAnimal(){
    Animal *pAnimal = new Animal();
    pAnimal->setName("Bernis");
    return pAnimal;
    }

int main(){
    Animal *pDog = createAnimal();
    pDog->speak();
    delete pDog; //!!!
}
```
##### You should more info about this!

### Table alocate memory (...) new & delete
```
Animal *pDogs = new Animal[10];
(...)
delete [] pDogs; //!!!
```
##### LIKE IN OTHER NEW MUST ```delete [] pointers;``` !!!!
```
char *pChars = new char[1000];
delete [] pChars;
```
