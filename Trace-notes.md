Here are some loose notes on the design of the xuml-populate code.

## Entry point

We begin in __main__.py initiating the logger, collecting arguments from the command line via argparse, resolving any supplied path and then creating an instance of System.

Assuming a path to the system package has been supplied via args.system, we'll create an instance of System.

## System

We assume that each top level directory in the system package is a domain package. The term package is interchangeable with directory, but the term 'package' implies that the contents conform to certain naming and organization policies to organize the intended content.

Within each domain package we look for one or more subsystem packages.

Each subsytem requires an executable class model (*.xcm) file. We parse that file using our class model parser [xcm-parser](https://github.com/modelint/xcm-parser)

For the first, and possibly only, class model, we'll grab the domain name and alias out of the parsed data.

Our System maintains a dictionary keyed by domain name named self.content. For each domain we keep a sub-dictionary keyed by subsystem name.  Using the [Elevator Case Study](https://github.com/modelint/elevator) as our example:

```
self.content:
  Elevator Management:
    subsystems:
      Elevator
         class model: cm_parse
         methods:
           # Methods content dictionary
         state models:
           # State models content dictionary
         external:
           # External entity content dictionary
```
   

