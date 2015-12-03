## .NET Framework Class Library 

### Garbage Collection
The .NET Framework's garbage collector manages the allocation and release of memory for your application. Each time you create a new object, the common language runtime allocates memory for the object from the managed heap. As long as address space is available in the managed heap, the runtime continues to allocate space for new objects. However, memory is not infinite. Eventually the garbage collector must perform a collection in order to free some memory. The garbage collector's optimizing engine determines the best time to perform a collection, based upon the allocations being made. When the garbage collector performs a collection, it checks for objects in the managed heap that are no longer being used by the application and performs the necessary operations to reclaim their memory.

### IDisposable Interface
Provides a mechanism for releasing unmanaged resources. The garbage collector automatically releases the memory allocated to a managed object when that object is no longer used. However, it is not possible to predict when garbage collection will occur. Furthermore, the garbage collector has no knowledge of unmanaged resources such as window handles, or open files and streams.
Use the Dispose method of this interface to explicitly release unmanaged resources in conjunction with the garbage collector. The consumer of an object can call this method when the object is no longer needed.
We should override Object.Finalize to free unmanaged resources in the event that the consumer forgets to call Dispose.

```
class BaseClass : IDisposable
{
   // Flag: Has Dispose already been called?
   bool disposed = false;

   // Public implementation of Dispose pattern callable by consumers.
   public void Dispose()
   { 
      Dispose(true);
      GC.SuppressFinalize(this);           
   }

   // Protected implementation of Dispose pattern.
   protected virtual void Dispose(bool disposing)
   {
      if (disposed)
         return; 
      if (disposing) {
         // Free any other managed objects here.
      }
      // Free any unmanaged objects here.
      disposed = true;
   }

   ~BaseClass()
   {
      Dispose(false);
   }
}
```


### IEnumerable Interface
Exposes an enumerator, which supports a simple iteration over a non-generic collection. _IEnumerable_ contains a single method, GetEnumerator, which returns an _IEnumerator_.
_IEnumerator_ provides the ability to iterate through the collection by exposing a _Current_ property and _MoveNext_ and _Reset_ methods.
[Click Here](https://msdn.microsoft.com/en-us/library/system.collections.ienumerable.aspx) for more details.

### IQueryable Interface
Provides functionality to evaluate queries against a specific data source wherein the type of the data is not specified.
Use namespace System.Linq. The IQueryable interface is intended for implementation by query providers. The IQueryable interface inherits the IEnumerable interface so that if it represents a query, the results of that query can be enumerated. 
Enumeration causes the expression tree associated with an IQueryable object to be executed.

```
public interface IQueryable : IEnumerable
{
  Type ElementType { get; }
  Expression Expression { get; }
  IQueryProvider Provider { get; }
}
```
As you can see, IQueryable contains a property of type Expression, this is the base type from which most variants of `Expression<T>` are derived.

      

### Yield Statement
Sends the next element of a collection to a For Each...Next statement.

## Data Type
#### Hashtable & Dictionary
- Hashtable and Dictionary are collection of data structures to hold data as key-value pairs.
- Dictionary is generic type, hash table is not a generic type.
- The Hashtable is a weakly typed data structure, so you can add keys and values of any Object Type to the Hashtable. 
 
 ```
 var dictionary = new Dictionary<int, string>();
 dictionary.add(1, "one");
 dictionary.add(1, "two");
 
 var hashtable = new Hashtable()
 hashtable.add(1, "one");
 hashtable.add(2, 2);
 ```


## LINQ
LINQ (Language Integrated Query) is uniform query syntax in C#  used to save and retrieve data from different sources.
SQL is a Structured Query Language used to save and retrieve data from a database. In the same way, LINQ is a structured query syntax built in C# used to save and retrieve data from different types of data sources like an Object Collection, SQL server database, XML, web service etc.
**Advantage**
- **Familiar language**: Developers don’t have to learn a new query language for each type of data source or data format.
- **Less coding**: It reduces the amount of code to be written as compared with a more traditional approach.
- **Readable code**: LINQ makes the code more readable so other developers can easily understand and maintain it.
- **Standardized way of querying multiple data sources**: The same LINQ syntax can be used to query multiple data sources.
- **Compile time safety of queries**: It provides type checking of objects at compile time.
- **IntelliSense Support**: LINQ provides IntelliSense for generic collections.
- **Shaping data**: You can retrieve data in different shapes

LINQ introduces standard, easily-learned patterns for querying and updating data, and the technology can be extended to support potentially any kind of data store.

Note -

> LINQ To Object in Lambda statement return `IEnumerable<T>`
> LINQ to SQL in lambda statement return `IQueryable<T>`


### Delegate
A delegate is an object that holds the reference to a method. Delegate is reference to piece of code that does something, exactly like method. In one form it could be function without name or more technically an anonymous function.

### Event
Event is a higher level of encapsulation over delegates. When we declare an event, then the client/Subscriber can only listen to the Event.

```
// a.cs
public class A
{
      public delegate void CallMe();

      public event CallMe CallMeHandler;
      
      void RaiseEvent()
      {
            if(CallHandler)
                CallHandler();      
      }
}

// b.cs

var obj = new A();

obj.CallMeHandler += new obj.CallMe(fun1);

void function fun1()
{
      
}


```


### Multicast Delegate
- A delegate that can have more than one element in its invocation list.
- A useful property of delegate objects is that multiple objects can be assigned to one delegate instance by using the + operator. The multicast delegate contains a list of the assigned delegates. When the multicast delegate is called, it invokes the delegates in the list, in order.
The - operator can be used to remove a component delegate from a multicast delegate.
- Multicast delegate is an extension of normal delegate. It helps you to point more than one method at a single moment of time.

Usage -
```
//Delegate delcaration
delegate void MyDelegate(string s);

void fun1(string s){
	Console.WriteLine("Hello {0}", s);
}

void fun2(string s){
	Console.WriteLine("Bye {0}", s);
}

//Declare the delegate instance
MyDelegate del1, del2, del3;

// create the delegate object which reference to fun1
del1 = fun1;
// create the delegate object which reference to fun2
del2 = fun2;
//The two delegates are combined to form del3
del3 = del1 + del2;
```

## Lambda Expression
A lambda expression is an anonymous function that you can use to create delegates or expression tree type


### Func
Func is one form of delegate. which could have any type & number of input argument and could return any type of output.
```
Func<int, string> exp = (x)=>{
		return (x *2).ToString();
};
```
### Predicate
If Func return the boolean value, that would have another name called Predicate.

### Action
Delegate which not return any value.
 

### Expression Tree
- Expression trees represent code in a tree-like data structure, where each node is an expression.
- Expression trees are also used in the dynamic language runtime (DLR) to provide interoperability between dynamic languages and the .NET Framework and to enable compiler writers to emit expression trees instead of Microsoft intermediate language (MSIL).
- Expression tree is a data structure that represent executable code.

To make a lambda expression be treated as an expression tree, assign or cast it to the type `Expression<T>`, where T is the type of the delegate that defines the expression's signature.
`Expression<TDelegate>` has four properties 
- **Body**
- **Parameter**
- **Node Type**
- **Type**


```
// lambda expression example
Fun<int, int, int> lambda = (a, b) => a + b;

// Expression Tree example
Expression<Predicate<int>> exp1 = n =>  n < 10;

Expression<Fun<int, int, int>> exp2 = ( a, b) => a + b;

// Body :  a + b
// Parameter : (a, b)
// Type  : Fun<int, int, int>

/// Compiling an Expression

int result = exp2.Compile()(3,2); // Result => 5

```

## Reflection
Reflection is the ability to find out information about objects, the application details (assemblies), its metadata at run-time.



## Dynamic Language Runtime(DLR)

The dynamic language runtime (DLR) is a new API in .NET Framework 4. The dynamic language runtime (DLR) is a runtime environment that adds a set of services for dynamic languages to the common language runtime (CLR). The DLR makes it easier to develop dynamic languages to run on the .NET Framework and to add dynamic features to statically typed languages.

### Dynamics
The dynamic type enables the operations in which it occurs to bypass compile-time type checking. Instead, these operations are resolved at run time.
In most cases, it functions like it has type **object**.

### ExpandoObject
Represents an object whose members can be dynamically added and removed at run time. Use namespec `System.Dynamics`.
Usage - 
```
dynamic person = new ExpandoObject();
person.Name = "John";
person.Age = 32;
```
[See more details](https://msdn.microsoft.com/en-us/library/system.dynamic.expandoobject.aspx)

### DynamicObject
Provides a base class for specifying dynamic behavior at run time. This class must be inherited from; you cannot instantiate it directly.

```
// The class derived from DynamicObject.
public class MyDynamicObject : DynamicObject
{
	 public override bool TryGetMember(GetMemberBinder binder, out object result)
	{
		
	}
	 // If you try to set a value of a property that is
    	// not defined in the class, this method is called.
	public override bool TrySetMember(SetMemberBinder binder, object value)
	{
	}    
}

dynamic obj  =new MyDynamicObject ();

```

## Thread / Async await / TPL( Task Parallel Library)


