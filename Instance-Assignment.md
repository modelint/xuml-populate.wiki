We split the assigment statement on the assignment operator (.= or ..= in Scrall) to obtain the left and right hand sides (lhs, rhs)

We also note the cardinality of the assignment as one or many instances assigned.

Next we create a Flow_ap named tuple for the executing instance flow.

Now we need to be careful here, because an assigner does not have an executing instance. So the xi_instance_flow is None in the case of an assigner Activity.

Now we process the rhs of our statement which, in the case of an instance assignment, will always be an instance set.

### Instance Set.process(...)

