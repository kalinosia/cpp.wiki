* Something what can store multiple elements of the same type
* Container manages memory, which is needed to store its elements
* Three classes of containers can be distinguished:
   * sequence containers
   * associative containers
   * unordered associative containers
* https://en.cppreference.com/w/cpp/container

# Contenery sekwencyjne:

## std::vector
* Array with a dynamic size, which is cache friendly.
* In case of being full, it allocates bigger chunk of memory.
* During reallocation, it reserves more memory than is needed.

![vectors ](https://1.bp.blogspot.com/-2nRrNSQAcZ4/WtmdJZLxptI/AAAAAAAAAq8/qKlSe3Hv-vMQjrWjHEdapEsvyDzgaB_XwCLcBGAs/s640/%25E8%259E%25A2%25E5%25B9%2595%25E6%2588%25AA%25E5%259C%2596%2B2018-04-20%2B00.56.03.png)

> template < class T, class Alloc = allocator<T> > class vector; // generic template

```
std::vector<std::string> surnames; //or double.... or int :)
std::vector<double> v2(10); //ten elements (0)
std::vector<int> primes{2, 3, 5, 7, 11};

std::cout<< "Front: " << primes.front() << '\n'; // Front: 2
std::cout<< "Back:" << primes.back() << '\n'; // Back: 11
std::cout<<primes.size()<<std::endl; //5

template <typename ForwardIterator>
void displayRange(ForwardIterator first, ForwardIterator last)
{
    while(first!= last) {
        std::cout<< *first++ << ", ";
    }
}

std::vector<int>v1;
v1.assign(3,50); //50, 50, 50
v1.push_back(25);
//v1.assign({3});//if i give, this, will be only 3 in vector
v1.at(1) = 88; // Set element 1

```
•Public methods related to vector's capacity:
* size
* empty
* capacity
* reserve
* shrink_to_fit
* max_size

more: https://en.cppreference.com/w/cpp/container/vector


## std::array

* Fixed size array, which is cache friendly.
* Zero-overhead in comparison to C-style array.
* Strong typing.
* Provides STL container interface.

![](https://image.slidesharecdn.com/codeclass5stlcpp-160109095952/95/stl-in-c-70-638.jpg?cb=1452333651)

* How to access elements:
   * at / operator[]
   * front / back
   * data
   * Using iterators:
       * begin / cbegin
       * end / cend
       * rbegin/ crbegin
       * rend / crend
* std::array::iterator is a random-access iterator

* Public methods related to array's capacity:
   * size
   * empty
   * max_size
* Other methods:
   * fill
   * swap
* In case of arraywe can use comparison operators.

```
std::array<int, 5> numbers;
std::cout<< std::boolalpha;
std::cout<< "Isempty: " << numbers.empty() << '\n';
std::cout<< "Size: " << numbers.size() << '\n';
std::cout<< "Max size: " << numbers.max_size();

std::array<int, 3> a1 {1, 2, 3};
std::array<int, 3> a2 {3, 3, 3};
a1.swap(a2);
std::printf("a1\n");
displayArray(a1);
std::printf("a2\n");
displayArray(a2);

std::array<int, 3> numbers;
numbers.fill(7);

```
## std::list

![](https://www.studytonight.com/cpp/stl/images/push_front.png)

* Doubly-linked list.
* Random access is not supported.
* Not cache friendly.
* May lead to memory fragmentation.
* Fast insert/remove operations.

![](https://www.thecrazyprogrammer.com/wp-content/uploads/2015/09/Doubly-Linked-List-in-C-and-C-.gif)

* How to access elements:
  * front / back
  * Using iterators:
    * begin / cbegin
    * end / cend
    * rbegin/ crbegin
    * rend / crend
* std::list::iterator is a bidirectional iterator

* How to modify list:
  * push_back/ push_front
  * pop_back/ pop_front
  * emplace_back/ emplace_front
  * insert / emplace
  * erase
  * clear
  * resize
  * swap
* Special operations of std::list:
  * sort
  * merge
  * splice
  * reverse
  * unique
  * remove / remove_if

```
  std::list<int> l1; //l1.size()=0
  l1.push_back(3);
  l1.push_front(1);
  l1.insert(++l1.begin(), 2); //l1.begin()-iterator, żeby odczytać *l1.begin(), ++l1.begin()to już następne miejsce(...)l[0]++=>l[1]
  std::list<int> l2 {10, 11, 12, 13};
  l1.swap(l2); //różne długości , można
  l1.resize(2); //zmniejszenie do 2 elementów - obcięcie, jak więcej to 0
  l3.sort(); //sort jak niesortowana, std::string też
  l2.remove_if( [](int n) { return n==1; }); //usuń jedynki, lub n>10 usuń jak większe od 10...
  l4.unique(); //usuwa powtarzające się...unikalna lista

//ODWRÓCONA BO R jak reverse !!!!!!!!!!!!! rbegin
  for (auto ritr = l3.rbegin(); ritr != l3.rend(); ++ritr) { //operacja na iteratorach
      std::cout << *ritr << " "; //wypisuje od ostatniego
  }

```

## std::forward_list

## std::deque