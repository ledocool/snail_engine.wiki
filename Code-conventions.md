### These conventions are listed as recommendations. Any violation should present if it _enhances readability_.

* Publicly accessible functions and public class methods should be named in camel case starting with capital letter. 
* Main function would be the only exception.
* Private functions and private class methods should start with lowercase letter.
* Class names should start with uppercase letter.
* Variables and public class members should be named in camel case, starting with lowercase letter.
* Private and protected class members should be prefixed with "_"
* Opening curly bracket after function, struct, namespace or class declaration should be on new line while brackets after if and for statements should share the same line as statement they were written for.
* Code must be encased in #ifndef/#define statements to ensure single inclusion of file during preprocessing.
* A soft limit of 80 symbols per line should be enforced.
```cpp
#ifndef MY_FILENAME_CPP
#define MY_FILENAME_CPP
 int main()
 {
    SomePublicFunction();
 }

 class SomeClass
 {
    public:
    int SomePublicFuntion()
    {
        if (_somePrivateValue) {
        //do stuff
        }
        return 0;
    }
    int someVariable;

    private:
    int somePrivateFunction()
    {
        for (int i=0; i<100; i++) {
        }
        return 0;
    }
    bool _somePrivateValue;
 }
#endif // MY_FILENAME_CPP
```
