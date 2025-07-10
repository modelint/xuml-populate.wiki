## Execution Unit

This is where we start processing the Scrall parse of an Activity component.

It is parsed as an Execution_Unit_a named tuple and our first step is to figure out whether this is a single, stand alone statement or a group of staements that were in brackets.

### process_method_statement_set(...)

