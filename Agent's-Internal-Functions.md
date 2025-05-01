```python
___.print_beliefs #  Print all agent's current beliefs-
___.print_goals #  Print all agent's current goals
___.print_plans #  Print all agent's current plans
___.print_events #  Print all agent's current events

"""
Prints the given arguments with the agent's name as a prefix.
Args:
    *args: The arguments to be printed.
    **kwargs: The keyword arguments to be printed.
Returns:
    None
"""
___.print(*args, **kwargs) 

"""
Connects agent to a target
Args: 
    target - Channel, Environment or str
	when target is str it searches for a file with str for its name
Returns: 
    Connected Channel, Environment or None
"""
___.connect_to(target: Environment | Channel | str)

"""
Disconnects agent from a target
Args: 
    target - Channel or Environment
Returns: 
    None
"""
___.disconnect_from(target: Channel | Environment)

"""
Adds one or more beliefs and(or) goals in agent
Args: 
    data_type - Belief, Goal, Beliefs and(or) Goals
Returns: 
    None
"""
___.add(data_type: Belief | Goal | Iterable[Belief | Goal])

"""
Removes one or more beliefs and(or) goals from agent
Args: 
    data_type - Belief, Goal, Beliefs and(or) Goals
Returns: 
    None
"""
___.rm(data_type: Belief | Goal | Iterable[Belief | Goal])

"""
Adds one or more plans in agent
Args: 
    plan - Plan or Plan List
Returns: 
    None
"""
def add_plan(plan: Plan | List[Plan]):

"""
Removes one or more plans from agent
Args: 
    plan - Plan or Plan List
Returns: 
    None
"""
def rm_plan(plan: Plan | List[Plan]):

"""
Checks if the agent has an belief, goal, plan or event
Args:
    data_type - Belief, Goal, Plan or Event
Returns:
    bool: True if has, False if not
"""
___.has(data_type: Belief | Goal | Plan | Event)

"""
Creates an test event for the given data_type
Args:
	data_type: The Belief or Goal to be tested
Returns:
	None
"""
___.test(self, data_type: Belief | Goal)

"""
Suspends the current plan for a given time or until a certain event is received.
Args:
	timeout: The time in seconds to suspend the plan. Defaults to None.
	event: The event to wait for. Defaults to None.
Returns:
	None
"""
___.wait(timeout: Optional[float] = None, event: Optional[Event] = None)

"""  
Retrieves a specific data from the agent's knowledge on the given data_type and search parameters
Args:
    data_type - Belief, Goal, Plan or Event: The type of data to retrieve.
    search_with - Belief, Goal, Plan or Event: The info to search with. Defaults to None.
    all - bool: Whether to return all matching data or just the first match. Defaults to False.
    ck_chng - bool: Whether to check the changes argument in the data. Defaults to True.
    ck_type - bool: Whether to check the type of the data. Defaults to True.
    ck_args - bool: Whether to check the arguments of the data. Defaults to True.
    ck_src - bool: Whether to check the source of the data. Defaults to True.
Returns:
    List[data] | data: The retrieved data of the specified type.
    If no matches are found, returns None.
"""  
___.get(data_type: Belief | Goal | Plan | Event,
        search_with:  Belief | Goal | Plan | Event = None,
        all = False, ck_chng=True, ck_type=True, ck_args=True, ck_src=True)
"""
ACTS = 	tell | untell |
	tellHow | untellHow |
	achieve | unachieve |
	askOne | askAll | askHow
	askOneReply | askAllReply | askHowReply

MSG = Belief | Ask | Goal | Plan | List[Belief | Ask | Goal | Plan]

Sends a message to target agent or agents, optionally through a channel
Args:
    target - str or List[str]: broadcast, target agent name or agents names to send the message to.
    act - ACTS: The directive of the message.
    msg - MSG: The message to send.
    channel - str: The channel to send the message through. Defaults to DEFAULT_CHANNEL.
Returns:
    None
"""
___.send(target: str | List[str], act: ACTS, msg: MSG, channel: str = DEFAULT_CHANNEL)

"""
Finds another agent's name also connected in an Environment or Channel
Args:
    agent_name - str or list[str]: The class agent or list containing the class name and instance name.
    cls_type - str or None: The type of class to search in. Defaults to None.	
    cls_name - str or None: The name of the class to search in. Defaults to None.
Returns:
    list[str] or None: A list of the names of the agents with the provided specifications.
"""
___.list_agents(agent_class: str | list[str],
  	    cls_type: Optional[str] = None,
  	    cls_name: Optional[str] = None)

"""
Perceives the specified environment(s) and updates the agent's beliefs.
Args:
    env_name str or list[str]: The name of the environment or a list of environment names to perceive.
        env_name can also accepts "all" to perceive all connected environments.
Returns:
    None:
"""
___.perceive(env_name: str | list[str])

"""
# Depreciated Method: Now you should directly use the environment function #
Retrieves the environment instance with the given name to make an action
Args:
    env_name - str: The name of the environment to retrieve.
Returns:
    Environment or None: The retrieved environment or None found.
"""
___.action(env_name: str)

"""
Stops and Removes all intentions and events from the intention and event list that both contains the given data_type.
Args:
	data_type: The data type to remove from the intentions.
Returns:
	None
"""
___.drop_all_desire(data_type: Belief | Goal)

"""
Stops and Removes the oldest intention and event from the intention and event list that both contains the given data_type.
Args:
	data_type: The data type to remove from the intentions.
Returns:
	None
"""
___.drop_desire(data_type: Belief | Goal)

"""
Removes all events from the event list that contains the given data_type.
Args:
	data_type: The data type to remove from the intentions.
Returns:
	None
"""
___.drop_all_event(data_type: Belief | Goal)

"""
Removes the oldest event from the event list that contains the given data_type.
Args:
	data_type: The data type to remove from the intentions.
Returns:
	None
"""
___.drop_event(data_type: Belief | Goal)

"""
Stops and Removes all intentions from the intention list that contains the given data_type.
Args:
	data_type: The data type to remove from the intentions.
Returns:
	None
"""
___.drop_all_intention(data_type: Belief | Goal)

"""
Stops and Removes the oldest intention from the intention list that contains the given data_type.
Args:
	data_type: The data type to remove from the intentions.
Returns:
	None
"""
___.drop_intention(data_type: Belief | Goal)

"""
Start the agent reasoning cycle manually.
Args:
    None
Returns:
    None
"""
___.start()

"""
Stop the cycle of the agent.
    
This method stops the cycle of the agent by setting the `stop_flag` event to True,
indicating that the cycle should be stopped. It also sets the `paused_agent` flag
to True, indicating that the agent has been paused.Finally, it sets the `running`
flag to False, indicating that the agent is no longer running.

Args:
    None
Returns:
    None
"""
___.stop_cycle()
```