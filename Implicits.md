 The knowledge of how to convert the Json object to the domain object has been provided by the 
 `import conversions.Converters._` statement at the top of the class: this wild-card import brings the set of *implicit* 
 converter methods into scope.  Implicit means that the Scala compiler, when faced with a seemingly incorrect assignment of
 types, will seek a method that is marked implicit and in the current scope bounds whose signature matches the required
 conversion.  E.g., if we wanted to assign a String to an Int, this would normally be prevented by the compiler:
 ```scala
 val i: Int = "1"
 error: type mismatch;
  found   : String("1")
  required: Int
        val i: Int = "1"
                     ^
 ```
 But if an implicit method was in scope with the signature: String => Int, a call to that method would be insetrted into the compiler output:
 ```scala
 implicit def asAnInteger(s: String) = s.toInt
 ```