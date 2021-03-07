
### Copy constructor
```
class Animal{
private:
    string name;
public:
    Animal() { cout << "Animal created. Constructor." << endl; }
    void setName(string nameSet) {this->name=nameSet;};
    void speak() const { cout << "My name is: " << name << endl; } //const prevent name="Julian";


}

int main(){
    Animal dog;
    dog.setName("Bobby");
    dog.speak();
 
    Animal cat = dog; //COPY
    cat.speak();
}