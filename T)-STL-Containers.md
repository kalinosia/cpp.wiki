* Something what can store multiple elements of the same type
* Container manages memory, which is needed to store its elements
* Three classes of containers can be distinguished:
   * sequence containers
   * associative containers
   * unordered associative containers
* https://en.cppreference.com/w/cpp/container

# std::vector
* Array with a dynamic size, which is cache friendly.
* In case of being full, it allocates bigger chunk of memory.
* During reallocation, it reserves more memory than is needed.

![vectors ](https://1.bp.blogspot.com/-2nRrNSQAcZ4/WtmdJZLxptI/AAAAAAAAAq8/qKlSe3Hv-vMQjrWjHEdapEsvyDzgaB_XwCLcBGAs/s640/%25E8%259E%25A2%25E5%25B9%2595%25E6%2588%25AA%25E5%259C%2596%2B2018-04-20%2B00.56.03.png)

> template < class T, class Alloc = allocator<T> > class vector; // generic template

```
std::vector<std::string> surnames; //or double.... or int :)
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
```
•Public methods related to vector's capacity:
* size
* empty
* capacity
* reserve
* shrink_to_fit
* max_size




# std::array

# std::list

# std::forward_list

# std::deque