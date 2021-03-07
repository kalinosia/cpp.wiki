## CHANGE VALUE
#### 1
```
int value1 = 8;
int &value2 = value1;
value2 = 10;

cout<< "1: "<< value1 <<", 2: "<< value2<<endl;  // 1: 10, 2:10
```
#### 2
```
void change_func(double &value){ //without & nothing change
value=6789;
}
int main(){
double value =123.45;
change_func(value);
}
```
#### 3
```
void change(int *value){
    *value =*value+10;
};


int main(){
int value =123;
change(&value);
cout<<value<<endl;
}
```
#### 4
```
int value_change(int value){ //int with return not void
return value+10; //or value+=10; return value;...
}
int main(){
int value_main = 10;
value_main=value_change(value_main);
cout<<value_main<<endl; // 20
```