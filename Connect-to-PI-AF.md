Connecting to a PI AF database is simplest by using the context manager:

```python
import PIconnect as PI

with PI.PIAFdatabase() as database:
    for child in database.children:
        print(child)
```

Selecting an element in the PI AF hierarchy can be done either through the `children` attribute of a `PIAFElement`, or by passing a path as a string to the `descendant` function:

```python
import PIconnect as PI

with PI.PIAFdatabase() as database:
    element = database.children['root'].children['child1']
    # This is equal to the following:
    element = database.descendant('root\\child1')
```
