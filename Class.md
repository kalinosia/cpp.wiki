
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