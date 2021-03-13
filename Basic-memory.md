## Memory

#### 1 bit to dwie opcje: 0 lub 1 - jest lub nie ma

### 1 bajt to 8 bitów, czyli 2 do potęgi 8

2^8 = 256

sizeof(char) = 1, czyli 1 bajt = 8 bitów = -128 do 128 

sizeof(int) = 4 = sizeof(long) = sizeof(float)

sizeof(long long) = 8 = sizeof(double)

sizeof(long double) = 12

##### sizeof( _POINTER_ ) = 8 {sizeof(int*)=sizeof(char*)=sizeof(string*) on a 64-bit machine !!! on 32 -> 4

https://en.cppreference.com/w/cpp/language/sizeof



***
### Reference = address
```
int number = 10;
cout<<&number<<endl; //output will be address of this int - 0x7ffedca8750c
```
### Pointers 
```
int number = 10;
int *pointer = &number;

cout<<number<<endl; //number
cout<<&number<<endl; //address of number
cout<<pointer<<endl;  //pointer = address of what point
cout<<*pointer<<endl; //what pointer point 
cout<<&pointer<<endl; //address of pointer
```
OUTPUT
```
10
0x7ffe03da3c24
0x7ffe03da3c24
10
0x7ffe03da3c28
```

***

# HEAP and STACK
#### Sterta i stos

> SCREENA WSTAWIĆ

Only Stack code without heap: -static memory allocation
```
#include <iostream>
int sum(int a, int b)
{
return a+b;
}
int main()
{
int a = 10;
int b = 20;
std::cout<<sum(a,b);
return 0;
}
```
Heap - dynamic allocation memory (...)
```
int* p;
p=new int;
*p=100; //(operator wyłuskania)
delete p;
```

***

### Dynamic array allocation
```
#include <iostream>

int main()
{
    int staticArray[] = {0,1,2,3,4,5,6,7,8,9};
    for (int i=0; i<10; i++){
        std::cout<<"staticArray["<<i<<"]: "<<std::flush;
        std::cout<<staticArray[i]<<std::endl;
    }
    
    int* dynamicArray = new int[10]; (wyrażenie new nie operator)
    for (int i=0; i<10; ++i){
        *(dynamicArray+i) = i*10;
    }
    for (int i=0; i<10; ++i){
        std::cout<<"dynamicArray["<<i<<"]: "<<std::flush;
        std::cout<<dynamicArray[i]<<std::endl; //cukier składniowy-ładniejszy zapis niż u góry
    }

    std::cout<<"Piąty(bo pierwsze 0) element tablicy: "<<*(dynamicArray+4);

    delete [] dynamicArray; //jeszcze przed pierwszym adresem jest rozmiar tablicy alokowany...size_t lub inaczej
}
```


***

#### Kopiowanie bloków pamięci
Przykład klasyczny:

`for( int i = 0; i < ilosc; i++ ) nowybufor[ i ] = starybufor[ i ];`

Przykład wydajniejszy:

`void * memcpy( void * adres_docelowy, const void * adres_zrodlowy, size_t ilosc );`

Jako pierwszy parametr (adres_docelowy) podajemy adres do pamięci pod którym mają się znaleźć nowe dane. Drugi parametr (adres_zrodlowy) to miejsce z którego dane mają zostać pobrane i również określamy je za pomocą adresu. Trzecim, a zarazem ostatnim parametrem (ilosc) jest ilość bajtów, jaka ma zostać przekopiowana ze źródła do celu.
Kopiując małe bloki pamięci różnicy w szybkości działania programu nie zaobserwujesz, jednak gdy przyjdzie Ci kopiować kilka MB danych różnice czasowe mogą być już bardzo odczuwalne.




