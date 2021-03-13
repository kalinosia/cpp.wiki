# Upcasting​
​is used to convert​
instance, pointer or reference​
of child class type​
into instance, pointer or reference​
(accordingly)​
of base class type.
This is always safe and can be performed implicitly.
# Downcasting​
is used to convert​
pointer or reference​
of base class type​
into pointer or reference​
(accordingly)​
of child class type.
This is often unsafe and must be performed explicitly.

# static_cast vs dynamic_cast
```
void func(Base* ptr) {​
    Child* casted_ptr = static_cast<Child*>(ptr);​
    …​
}
```
_User MUST ensure safety of such operation – no runtime checks!_
```
void func(Base* ptr) {​
    Child* casted_ptr = dynamic_cast<Child*>(ptr);​
    if (casted_ptr) {​
        …​
    }​
}
```
_Can be used to check if pointer of base type points to child class object of given type. Requires RTTI and polymorphic classes to work. It is always safe – if conversion is not possible, then nullptr is returned._