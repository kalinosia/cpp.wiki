A - base class

A<-B
A<-C Is inherited by these two…

B<-D->C Which are simultaneously inherited by this one.

Two times const. and destr. 

SOLVE: 
```
class A {};
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};

