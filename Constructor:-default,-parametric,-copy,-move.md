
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