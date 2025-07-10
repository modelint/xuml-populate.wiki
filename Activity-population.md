## Activity

### process_execution_units()

Here we populate the Activities for both Methods and States.  We start by populating each Method.

## Method population

Our Activity python class has a dictonary: cls.methods created earlier with a dictionary keyed as follows:

```
class name:
    method name:
        anum : <Activity ID> str
        domain : <Domain Name> str
        text : <unparsed text> str  // for generating useful error messages and diagnostics
        parse : <parsed method> // Output from the method Scrall parser
```

Using the Cabin.Ping method as an example, we see:

```
Cabin:
    Ping:
        anum : 'A7'
        domain : 'Elevator Management'
        text : ...
        parse : [[Execution_Unit_a(statement_set=...
```

We iterate through each class and method creating an instance of Method Activity to perform the action population, sending the
method name, class name, entire method data item, ex: Ping: anum, domain, text, parse.
    
        