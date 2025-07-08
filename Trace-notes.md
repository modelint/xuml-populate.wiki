Here are some loose notes on the design of the xuml-populate code.

## Entry point

We begin in __main__.py initiating the logger, collecting arguments from the command line usin argparse, resolving any supplied path and then creating an instance of System.

Assuming a path to the system package has been supplied via args.system, we'll create an instance of System.

