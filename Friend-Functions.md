In C++, a "friend" method is a function or a class that is granted access to the private and protected members of another class. This allows the friend function or class to manipulate the private and protected members of the other class, even though they are not members of that class.

To declare a function or class as a friend of another class, the friend keyword is used in the class definition. Here is an example:

arduino

class MyClass {
private:
  int x;
  void privateMethod();
public:
  friend void friendFunction(MyClass& obj);  // friend function declaration
  friend class FriendClass;                  // friend class declaration
};

In this example, the friendFunction() and FriendClass are declared as friend entities of MyClass. They can access the private and protected members of MyClass.

Here's an example of a friend function that accesses the private member of MyClass:

vbnet

void friendFunction(MyClass& obj) {
    obj.x = 10;     // friend function can access private member of MyClass
    obj.privateMethod(); // friend function can access private method of MyClass
}
