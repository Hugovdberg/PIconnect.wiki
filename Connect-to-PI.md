Connecting to a PI server is simplest by using the context manager:

```python
import PIconnect as PI

with PI.PIServer() as server:
    print(server)
```

Selecting one or more PI Points in the PI system can be done using the `search` function:

```python
import PIconnect as PI

with PI.PIServer() as server:
    for point in server.search('*'):
        print(point)
```
