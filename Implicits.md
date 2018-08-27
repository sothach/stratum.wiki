Implicits are a mechanism whereby the Scala compiler, when faced with a seemingly incorrect assignment of types, will seek a method that is marked `implicit` and is in the current scope bounds and whose signature matches the required conversion.  E.g., if we wanted to assign a String to an Int, this would normally be prevented by the compiler:
 ```scala
 val i: Int = "1"
 error: type mismatch;
  found   : String("1")
  required: Int
        val i: Int = "1"
                     ^
 ```
But if an implicit method was in scope with the signature: `String => Int`, a call to that method would be inserted into the compiler output:
 ```scala
 implicit def asAnInteger(s: String) = s.toInt
 ```