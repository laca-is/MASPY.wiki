![maspy-parking-diag](https://github.com/user-attachments/assets/9e43a855-bccc-46c5-84ef-0afe28b95f09)
This example comprises two types of agents, one environment and the utilization of a communication protocol for the negotiation.

The Driver:
```python
class Driver(Agent):
    def __init__(self, agt_name, budget, counter, wait):
        super().__init__(agt_name)
        self.counter = counter
        self.wait_time = wait
        self.last_price = 0
        self.add(Belief("budget",budget,adds_event=False))
```

The Manager:
```python
class Manager(Agent):
    def __init__(self, agt_name=None):
        super().__init__(agt_name,read_all_mail=True)
        self.add(Belief("spotPrice",15,adds_event=False))
        self.add(Belief("minPrice",10,adds_event=False))
        self.add(Goal("broadcast_price"))
```

The Environment:
```python
class Parking(Environment):
    def __init__(self, env_name,nr_spots=10):
        super().__init__(env_name)
        self.create(Percept("sold_spots",0,"Spots",False))
        self.print(f"Starting parking with {nr_spots} spots")
        for n in range(1,nr_spots+1):
            self.create(Percept("spot",(n,"free"),"Spots",False))
```


![barchart2](https://github.com/user-attachments/assets/6c73f314-9175-42da-82b7-cc3655a3dade)
