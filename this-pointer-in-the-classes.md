C++ has a pointer called 'this'.

'this' returns its own address.

There are a few cases where 'this' might be necessary, but often using it is considered a stylistic preference.

Note in the program below, to compare the Area of the Shape's own area with the area of the shape

  //Use 'this' to compare areas
 //The class functions
      int compareWithThis(Shape shape) 
      {
         //return the area of the calling shape
         return this->Area() > shape.Area(); 
      }