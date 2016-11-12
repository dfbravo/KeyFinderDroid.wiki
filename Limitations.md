
# Does not track changes to objects
KDF’s analysis is limited to looking for assignment statements, it does not track if objects are modified from its creation to its use. If the key data comes from a StringBuilder object, or it is extracted from a JSONObject, KDF will resolve to the statement that created that object. The key data is not found, but it gives the user an idea of where it may come from.

```java

    public static void main (String args[]) {
        SecretKeySpec key = new SecretKeySpec(generateKey().getBytes(), "AES");
    }

    protected String generateKey() {
        StringBuilder sb = new StringBuilder();
        sb.append("thisisthekey");
        return sb.toString();
    }
```
The example above generates the graph below.  KDF finds the ```SecretKeySpec``` constructor and traces the key information to the ```generateKey()``` function. The the definition of the return ```Value``` is traced back to the creation of the ```StrinBuilder``` object. The tool does not detect that the key data was actually appended to the ```StringBuilder```.

# Empty DOT files in output
A DOT file is created for each of the functions in ```KeyConstructors.txt```. If there are no callsites for that function in the code, then the DOT file will be empty.

# Empty Methods in the Graph
There may be empty methods in the graph and that usually means that the method has no body. This case is evident of methods from the Java language such as the ```String.getBytes()``` method. 

If the method that is empty is part of the APK, then that means that KDF was unable to resolve the variable properly and the analysis ended at that method.
