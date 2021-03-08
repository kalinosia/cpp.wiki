
## STRING
```
char c = 'a';
string some(3, c);
cout<<some<<endl; //aaa
c++; //c='b'
```

### Table string vs char
```
string table_str[] = {"mama", "ma", "kota"};
char table_char[] = {'h', 'e', 'l', 'l', 'o'};
cout<<table_str<<endl; //---> 0x7256d9a58110 - address of first element
cout<<table_char<<endl; // ---> hello -->!!!

//ALSO
char table_char_second[]="hello";
cout<<table_char_second<<endl; //---> hello
cout << sizeof(table_char_second)<<endl; //---> 6 !!! why? 5 letters + \0
```
**MORE IN POINTERS!**