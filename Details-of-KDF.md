
KDF uses code from Flowdroid to take an APK as input. It then uses Soot to create a callgraph of the application. Soot uses the Jimple as the Intermediate Representation on which it performs the analysis. KDF contains lines of Jimple as its output, thus requiring the user to convert the application code to Jimple in order to verify the results. A script is provided to perform the conversion. Additionally, the IDE CodeInspect can be used to directly import an APK, which is converted to Jimple. CodeInspect drastically helps when verifying the output of KDF. 

For a brief description:
```Body``` represents the body of a Java method.
```Unit``` represents a line of Jimple code.
```Value``` represents a variable.
```Local``` represents a local variable within a ```Body```


KDF looks for the a subset implementing classes of the KeySpec interface. The list can be found in the the file ```MethodToFind.txt```. The constructors for each of these classes takes in the key data as their first parameter. 

KDF looks for the callsite to each of these constructors, which are represented as ```Unit```s, and looks for the data that goes into the first parameter. The parameters are represented as ```Value```s. The ```SimpleLocalDefs``` is used to find the where the definition of a ```Local``` variable. Variables used within the function are usually ```Local```s, with the exception of class fields. The ```SimpleLocalDefs``` class returns a list of ```Value```s which are the definition of the ```Value``` we are currently testing. The definition of each of these new ```Value```s is obtained using the same method ad infinitum until the one of the following cases is encountered:
The definition comes from a parameter
The definition is a ```Constant```
The definition cannot be resolved any further. KDF supports a subset of expressions (binary operations, unary operations, assignments, invoke expressions, etc…). KDF stops if it encounters an expression that it does not support.

If KDF encounters a ```Value``` whose definition comes from a parameter, it looks at the callers of the current method. It grabs the ```Body``` of each caller and looks for callsites of the method that was previously under test. It looks at the parameters whose definition must be resolved and repeats the process described above. 


KDF uses various custom classes to keep track of the data it finds. The definition of a variable may span multiple methods. This behaviour is captured in a DefGraph, which contains nodes representing each method. The ```MethodNode``` class was created to keep track of the methods involved in the path. ```MethodNode``` nodes are linked by two types of edges: parameter passing edges (```PPEdge```) and return value edges (```RVEdge```). 

When the definition of a ```Value``` is resolved to be a parameter of the current method, KDF looks for the caller of the method. This type caller-callee relationship represented by a parameter passing edge, which captures which parameter indices we are interested in analyzing. Another type caller-callee relationship occurs when the return value of a function call is assigned to the variable. If we are trying to resolve the definition of the variable, we need to trace the path through the function that is called. We resolve the definition of the return value with the method described above. If the definition is resolved to a parameter of the callee function, then we know which ```Value```s to resolve in the caller function. This behaviour is similar to a parameter passing edge, but it is not always the case that the definition is resolved to a parameter. 

Each ```MethodNode``` contains at least one variable whose definition we are trying to resolve; these are the starting ```DefNode```s. Each ```DefNode``` contains data about the current ```Value``` under test, and the ```Unit``` where it is found. Each ```DefNode``` also contains a predecessor ```DefNode``` that led to this current node, and a list of neighbour ```DefNode```s that represent nodes that were created by resolving the current ```Value``` under test. In essence, there is a chain of ```DefNode```s that represent a path that leads to the origin of the key data, and the starting node is stored in the containing ```MethodNode```.
