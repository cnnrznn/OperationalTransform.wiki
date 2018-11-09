Welcome to the OperationalTransform wiki!

The purpose of this project is to provide a general-purpose engine for group collaboration.
The operations provided in this implementation are for simple document editing, but different operations may be substituted for other applications.
Operational transforms are used to resolve conflicts between multiple collaborators.

Operational transforms give us the following properties:
1. Local operations can be applied instantly
2. Once all updates propagate, each client will have a consistent view
3. Communication is efficient, only state deltas are sent between the server and clients
