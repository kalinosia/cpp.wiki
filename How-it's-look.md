### INCLUDE AND USING
##### BIBLIOTEKI
`#include <iostream>`
##### PLIKI KTÓRE MAMY W PROJEKCIE
`#include "nazwapliku.rozszerzenie"` (np. "headers.h")
##### NAMESPACE
`using namespace std;`

Możemy tworzyć w innych plikach i dodawać. Np.:

```
#include <iostream>

....

namespace{

class.....

....

}
```

### OUTPUT
```
std::cout << "Hello world!" << std::endl; 

std::cout << "Hello world second!" << flush;
```
### INPUT
```
string name;

std::cout << "Your name is : " << flush;

std::cin >> name;
```


