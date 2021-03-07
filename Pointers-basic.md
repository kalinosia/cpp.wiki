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

##### IN CAHR & STRINGS THE SAME and:
cout<<(*pointer)[2]<<endl;

## TABLE
```
int table[5]={1,2,3,4,5};
int *pointer = table; //point to table not to address
cout<<*pointer<<endl; ==> cout<<&table<<endl; 
pointer=pointer+2; //USE IN FOR LOOP EXAMPLE <------ ...;i++,pointer++){....
cout << *pointer <<endl; (table[0]+2=table[2] => 3)
int *point_to_last = &table[2]; //while loop example
```
##### STRING, CHAR THE SAME : 
```
string table[3]={"mama", "dama", "kama"};
....
```
##### SIZE
```
cout<<sizeof(string)<<endl; //size of string = 8
cout<<sizeof(table)<<endl; //size of string x how many in table (3) = 24
cout<<sizeof(table[0])<<endl; //size of first element (string size) = 8
cout<<table[0].size()<<endl; //lenght of first element = 4 (mama) <------
```
#### HOW MANY ELEMENTS IN TABLE
```
int elements = sizeof(table)/sizeof(string); //if string
```


