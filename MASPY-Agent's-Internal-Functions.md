# Functions available for MASPY Agent Instances

### Information Management
```python
add(data_type: Belief | Goal | Iterable[Belief | Goal], instant: bool = False) -> None
# Adds one or more beliefs and(or) goals to the agent
# Can choose to treat the new event instantly or not
"""
    Args: 
        data_type (Belief, Goal, Beliefs and(or) Goals): The Information to be ddded
        instant (bool): If the created Event will be treated instantly
"""

rm(self, data_type: Belief | Goal | Iterable[Belief | Goal], instant: bool = False) -> None
# Removes one or more beliefs and(or) goals from the agent
# Can choose to treat the new event instantly or not
"""
    Args: 
        data_type (Belief, Goal, Beliefs and(or) Goals): The Information to be removed
        instant (bool): If the created Event will be treated instantly
"""

add_plan(plan: Plan | Iterable[Plan]) -> None
# Adds one or more plans to the agent
"""
    Args: 
        plan (Plan or Plan List): The Plans to be added
"""

rm_plan(plan: Plan | Iterable[Plan]) -> None
# Removes one or more plans from the agent
"""
    Args: 
        plan (Plan or Plan List): The Plans to be removed
"""

has(data_type: Belief | Goal | Plan | Event) -> bool
# Checks if the agent has a belief, goal, plan, or event
"""
    Args:
         data_type (Belief, Goal, Plan, or Event): The Information to be checked
    Returns:
         bool: True if it has, False if not
"""

perceive(env_name: str | list[str])
# Perceives the specified environment(s) and updates the agent's beliefs.
"""
    Args:
        (str or list of strs): The name of the environment or a list of environment names to perceive.
            env_name can also accept "all" to perceive all connected environments.
"""
```

### Printing

```python
# Properties:
print_beliefs #  Prints all the agent's current beliefs
print_goals   #  Prints all the agent's current goals
print_plans   #  Prints all the agent's current plans
print_events  #  Prints all the agent's current events

print(*args, **kwargs) -> None
# Prints the given arguments with the agent's name as a prefix.
"""
  Args:
      *args: The arguments to be printed.
      **kwargs: The keyword arguments to be printed.
"""
```

### Communication
```python
"""
ACTS = 	tell | untell |
	tellHow | untellHow |
	achieve | unachieve |
	askOne | askAll | askHow
	askOneReply | askAllReply | askHowReply

MSG = Belief | Ask | Goal | Plan | List[Belief | Ask | Goal | Plan]
"""
send(target: str | List[str], act: ACTS, msg: MSG, channel: str = DEFAULT_CHANNEL)
# Sends a message to a target agent or list of agents, optionally through a channel
"""
    Args:
        target (str or List[str]): a broadcast, target agent name, or agent names to send the message to.
        act (ACTS): The directive of the message.
        msg (MSG): The message to send.
        channel (str): The channel to send the message through. Defaults to DEFAULT_CHANNEL.
    Returns:
        An MSG when a reply is being waited for. None otherwise.
"""
```

### Connection
```python
connect_to(target: Environment | Channel | str) -> Environment | Channel | None
# Connects agent to a target
"""
    Args: 
        target (Channel, Environment): Connects to the given instance
	       (str): Searches for a file with 'str' filename to connect
    Returns: 
        Connected Environment or Channel
        None when no connectable target found
"""

disconnect_from(target: Environment | Channel | str)
# Disconnects the agent from a target
"""
    Args: 
        target (Environment, Channel, or str): Disconnects from the connected target
"""
```

### Search
```python
get(data_type: Belief | Goal | Plan | Event,
    search_with:  Belief | Goal | Plan | Event = None,
    all = False, ck_chng=True, ck_type=True, ck_args=True, ck_src=True) 
-> Belief | Goal | Plan | Event | List[Belief | Goal | Plan | Event] | None
# Retrieves specific data from the agent's knowledge on the given data_type and search parameters
"""
    Args:
        data_type (Belief, Goal, Plan, or Event): The type of data to retrieve.
        search_with (Belief, Goal, Pla,n or Event): The info to search with. Defaults to None.
        all (bool): Whether to return all matching data or just the first match. Defaults to False.
        ck_chng (bool): Whether to check the changes argument in the data. Defaults to True.
        ck_type (bool): Whether to check the type of the data. Defaults to True.
        ck_args (bool): Whether to check the arguments of the data. Defaults to True.
        ck_src (bool): Whether to check the source of the data. Defaults to True.
    Returns:
        Belief, Goal, Plan, Event, or a list of these: The retrieved data of the specified type.
        None: If no matches are found, it returns None.
"""  

list_agents(agent_class: str | List[str],
  	    cls_type: Optional[str] = None,
  	    cls_name: Optional[str] = None) 
-> List[str] | None
# Finds other agent(s) name(s) also connected to an Environment or Channel
"""
    Args:
        agent_name (str or List[str]): The class agent or list containing the class name and instance name.
        cls_type (str or None): The type of class to search in. Defaults to None.	
        cls_name (str or None): The name of the class to search in. Defaults to None.
    Returns:
        list[str]: A list of the names of the agents with the provided specifications.
        None: When no agent with the specifications is found.
"""
```

### Intention Management
```python
wait(timeout: Optional[float] = None, event: Optional[Event] = None) -> None
# Suspends the current plan for a given time or until a certain event is received.
"""
    Args:
	timeout (float or None): The time in seconds to suspend the plan. Defaults to None.
	event (Event or None): The event to wait for. Defaults to None.
"""

drop_all_desire(data_type: Belief | Goal) -> None
# Stops and removes all intentions and events from the agent that contain the given data_type.
"""
    Args:
	data_type (Belief or Goal): The data type used to remove intentions and events.
"""

drop_desire(data_type: Belief | Goal) -> None
# Stops and removes the oldest intention and event from the agent that contains the given data_type.
"""
    Args:
	data_type (Belief or Goal): The data type used to remove the intention and event.

"""

drop_all_event(data_type: Belief | Goal)
# Removes all events from the agent that contain the given data_type.
"""
   Args:
	data_type (Belief or Goal): The data type used to remove the events.
"""

drop_event(data_type: Belief | Goal)
# Removes the oldest event from the agent that contains the given data_type.
"""
   Args:
	data_type (Belief or Goal): The data type used to remove the event.
"""

drop_all_intention(data_type: Belief | Goal)
# Stops and removes all intentions from the agent that contain the given data_type.
"""
   Args:
	data_type (Belief or Goal): The data type used to remove the intentions.
"""

drop_intention(data_type: Belief | Goal)
# Stops and removes the intention from the agent that contains the given data_type.
"""
   Args:
	data_type (Belief or Goal): The data type used to remove the intention.
"""
```