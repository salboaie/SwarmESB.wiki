### What is a context?
  Basicaly a _context_ is just an JS object that get manipulated in swarm phases. A context have an contextId where that contextId can be the id of the current tenant (tenantId), or the id of current session (sessionId), or a randomly generated id (generated in a swarm constructor for instance)

In all adaptors, a global function is availabe: **_getContext(contextId, [global])_**

When optional argument global is true,the name space where that context is created or looked up is global in adaptor, otherwise the context is unique in current tenant( the tenant that started current swarm). It means that 2 tenants can have 2 different contexts that have the same name.

To delete a context to avoid memory leaks, a function **_deleteContext(contextId, [global])_** should be called