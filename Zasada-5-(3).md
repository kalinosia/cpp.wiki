_„If your class needs **custom destructor**, **copy constructor**, or **assignment operator**, then most likely you have to explicitly define all of them.”​_
_*since C++11, we also have to take care of **move constructor** and **move assignment operator**._
  
WHY?!

because when in constructor (exapmle default) we give some ptr and we don't have copy constructor, while coping we don't get ptr. In destructor we have delete ptr. So what will happen when we call destructor while don't have ptr (from coping..).
> Try delete something not exist.