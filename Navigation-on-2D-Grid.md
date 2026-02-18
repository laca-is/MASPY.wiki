# BDI Diagram of the Navigational Example
![maspy-Walker-diag](https://github.com/user-attachments/assets/ea389b40-9437-4135-8884-07bb06098a3f)
The diagram presents the connections between agents and the environment, and the actions of agents through beliefs and goals.
- The Walker has: 
  - two initial Beliefs: path_graph and wall_set, for its internal map and one goal: move, for finding the target.
  - two Plans, both using the goal to move: one when he doesnt know the target, and another when he does.
- The Map has:
  - two initial Percepts: the target itself and the agent position.
  - one Action: for moving in a specified direction. 

This example comprises _n_ walker agents, that are placed randomly in a 2D grid with configurable number of walls and dimensions. 

|Pygame UI| Example Diagram|
|---|---|
|<img width="400" height="399" alt="walker-map-3" src="https://github.com/user-attachments/assets/838aeb4c-3a2f-4c3c-9edf-044ffa824523" />|<img width="400" height="399" alt="walker4" src="https://github.com/user-attachments/assets/83654272-a8a0-4144-b26a-3a7cf6b9d415" />|

### [Video of Full Presentation and Execution of the Example](https://www.youtube.com/watch?v=lCmhwQbLJls)

## Reproduction of this Example
Requirements:
- Install
  - [MASPY Framework](https://github.com/laca-is/MASPY)
  - [MASPY-GUI](https://github.com/laca-is/MASPY-GUI)
  - [Pygame](https://github.com/pygame/pygame)
- Download and Run
  - [Navigation Example Code](https://github.com/laca-is/MASPY/tree/main/examples/2D-Navigation-Learn)

## The Walker:
- Each walker agent partially trains to find the target, starting from their placed position.
- These agents communicate exchanging information about the paths they took, the walls they found and the target location.
- Agents can only perceive the position they are in. They cant see ahead of them, unless using their internal map.
  - This is done with the Agent's internal method filter_perceptions() adding a focus to oly perceive percepts with the agent name
- Agents start with the Path and Wall Beliefs empty, and the Goal to move
- Its during the Walker initialization that the partial training happens.

```python
class Walker(Agent):
    ddef __init__(self, name, map: Environment, episodes: int):
        super().__init__(name, max_intentions=1)
        self.filter_perceptions(add, focus, self.my_name)

        # Adds Map Model to Policy and Trains on it
        
        self.add(Belief("Path_Graph", dict()))
        self.add(Belief("Wall_Set", []))
        self.add(Goal("move"))

    @pl(gain, Goal("move"), Belief("target", (Any,Any)) & Belief("agt_position", (Any,Any), "Map"))
    def best_move(self, src, target, position):
        # Moves with A* Algorithm Based on Internal Map and Target
        # Does a Manual Perception of Map
        # Update of Map/Wall Beliefs and informs other Walkers
        # When arrived, stops cycle, otherwise does another move


    @pl(gain, Goal("move"), Belief("agt_position", (Any,Any), "Map"))
    def make_move(self, src, position):
        # Moves with best known action Based on Training
        # Does a Manual Perception of Map
        # Update of Map/Wall Beliefs and Informs other Walkers
        # When arrived, sends targets to other Walkers and stops cycle, otherwise does another move 
```

## The Map:
- Can have any 2 dimensional sizes and a set number of percetage of walls
  - With a larger Wall percentage, an error can happen where the Map can be impossible to traverse completely.
  - When this occurs the Systems throws a error in generate_map_with_walls()
- Starts with a perception for the random target and for the walls
- Whenever a new Walker connects to the Map, it is assigned a random position
  - This position is set to be at least 2 cells of distance of the target.
```python
class Map(Environment):
    def __init__(self, map_size, walls_prob):
        super().__init__()
        self.moves = {
            "up": (0, -1),"down": (0, 1), 
            "right": (1, 0), "left": (-1, 0),
        }
        positions = generate_map_with_walls(map_size*, target, walls_prob)

        self.create(Percept("target", target))
        for wall in positions[0]:
            self.create(Percept("wall", wall))
        self.create(Percept("position", positions[1], listed))
        self.possible_starts = "off-policy"
        
    def on_connect(self, agt):
        # When a Walker connects to Map, assign random position
        # Saved as an Map Percept

    @action(listed, ["up", "down", "left", "right"], move_transition)
    def move(self, agt, direction):
        # Moves Walker position on the Map based on direction.

```
# Video of Example Execution

### [Video of Full Presentation and Execution of the Example](https://www.youtube.com/watch?v=lCmhwQbLJls)

Sample Execution of 6 walkers, 10x10 Map with 20% walls

Each Walker Trains with 2000 episodes

![walker-vid](https://github.com/user-attachments/assets/96aabc5b-8055-456c-a5a0-bcdac3ce0e54)
