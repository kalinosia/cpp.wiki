```
int value = 10;
int *pointer = &value;

cout << value << endl << &value << endl;
cout << pointer << endl << *pointer << endl << &pointer << endl ;
```
### OUTPUT:
```
10 _(value)_
0x7d4a4528dbe8 _(&value)_
0x7d4a4528dbe8 _(pointer)_
10 _(*pointer)_
0x7d4a4528dbe4 _(&pointer)_
```


