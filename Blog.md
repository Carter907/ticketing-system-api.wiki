This blog will help me keep track of what I've learned and what progress I can take next.

### Dependency Inversion

In FastAPI, examples of this are when we pass in Param, Header, or other Depends-like arguments.

These values are automatically fed into our arguments when we used them.

### Validation

we can add validation to pydantic models by adding a default value `Field(..., [contraints])`
