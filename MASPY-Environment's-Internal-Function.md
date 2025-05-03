# Functions available for MASPY Environment Instances

### Information Management
```python
create(percept: Percept | List[Percept]) -> None
# Creates in the environment one or multiple percepts
"""
    Args:
        percept (Percept or list of Percepts): The one or multiple Percepts to be added to the environment.
"""

change(old_percept: Percept, new_args: Any) -> None
# Changes the arguments of a percept
"""
    Args:
        old_percept (Percept): The percept to be changed.
        new_args (Any): The new arguments for the old percept.
"""

delete(percept: Percept | List[Percept]) -> None
# Deletes from the environment one or multiple percepts
"""
    Args:
        percept (Percept or list of Percepts): The one or multiple Percepts to be removed from the environment.
"""
```

### Printing
```python
Property
print_percepts # prints all the environment's current percepts

print(*args, **kwargs ) -> None
# Prints the given arguments with the environment's name as a prefix.
"""
    Args:
        *args: The arguments to be printed.
        **kwargs: The keyword arguments to be printed.
"""
```

### Search
```python
get(percept: Percept, all: bool = False, ck_group: bool = False, ck_args: bool = True) 
-> Percept | List[Percept] | None
# Retrieves from the environment one or multiple percepts that match the given parameters
"""
    Args:
        percept (Percept): The percept to search for.
        all (bool): If True, returns all matching percepts. Defaults to False.
        ck_group (bool): Whether to check the group of the percept. Defaults to False.
        ck_args (bool): Whether to check the arguments of the percept. Defaults to True.
    Returns:
        Percept or list of Percepts: The retrieved percept(s).
        If no matches are found, returns None.
"""
```