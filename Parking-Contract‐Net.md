# BDI Diagram of the Parking Example
![maspy-parking-diag](https://github.com/user-attachments/assets/9e43a855-bccc-46c5-84ef-0afe28b95f09)
This example comprises two types of agents, one environment and the utilization of a communication protocol for the negotiation.
Full Code: https://github.com/laca-is/MASPY/blob/main/examples/ex_parking.py

## The Driver:
  - Starts with a budget Belief, a counter, and a wait value.
  - Plan check_price triggered by gaining the Goal checkPrice with the context Belief budget(Min,Max)
     - This plan considers the given price by the manager and returns a answer
  - Plan park_on_spot triggered by gaining the Goal park(Parking, ID)
     - With this plan the Driver parks on the given spot and after a while (wait value) leaves it
```python
class Driver(Agent):
    def __init__(self, agt_name, budget, counter, wait):
        super().__init__(agt_name)
        self.counter = counter
        self.wait_time = wait
        self.last_price = 0
        self.add(Belief("budget",budget,adds_event=False))

    @pl(gain,Goal("checkPrice",Any),Belief("budget",(Any,Any)))
    def check_price(self,src,given_price,budget):
       ...

    @pl(gain,Goal("park",(Any,Any)))
    def park_on_spot(self,src,spot):
       ...
```

## The Manager:
  - Starts with Beliefs about the desired price for a spot and its minimal price.
  - Also, a Goal for broadcasting the desired price.
  - Plan send_price triggered by gaining the Goal broadcast_price with the context Belief spotPrice(Value)
    - This plan send the desired price (Value) to every Driver
  - Plan offer_response triggered by gaining the Goal offer_answer(Offer,Answer) with context Belief minPrice(Value)
    - This plan considers the Driver response and answers him
  - Plan send_spot triggered by gaining the Goal SendSpot(Agent) with context Belief spot(ID,"free") from Parking
    - This plan is only executed when a spot is successfully sold to a Driver Agent and there's a spot "free"
    - It then sends the spot to the Driver in question for it to park
```python
class Manager(Agent):
    def __init__(self, agt_name=None):
        super().__init__(agt_name,read_all_mail=True)
        self.add(Belief("spotPrice",15,adds_event=False))
        self.add(Belief("minPrice",10,adds_event=False))
        self.add(Goal("broadcast_price"))

    @pl(gain,Goal("broadcast_price"), Belief("spotPrice",Any))
    def send_price(self,src,spot_price):
       ...

    @pl(gain,Goal("offer_answer",(Any,Any)), Belief("minPrice",Any))
    def offer_response(self,src,offer_answer,min_price):
       ...

    @pl(gain,Goal("SendSpot",Any), Belief("spot",(Any,"free"),"Parking"))        
    def send_spot(self, src, agent, spot):
       ...
```

## The Parking:
  - Starts 'n' spots percepts
  - The Environment Plan park_spot for an Agent to Park in a spot with a given ID
  - The Environment Plan leave_spot for an Agent to Leave its spot
```python
class Parking(Environment):
    def __init__(self, env_name,nr_spots=10):
        super().__init__(env_name)
        self.print(f"Starting parking with {nr_spots} spots")
        for n in range(1,nr_spots+1):
            self.create(Percept("spot",(n,"free"),"Spots",False))

    def park_spot(self, agt, spot_id):
       ...
    
    def leave_spot(self, agt):
       ...

```
# Video of Example Execution
Sample Execution of 5 Drivers:

![ezgif-357f879d115893](https://github.com/user-attachments/assets/a449f1ef-18db-4ccd-8b32-34220890ef1e)

Full Video:

https://www.youtube.com/watch?v=cYrcT4T3rik

# Execution Results for Different Driver Numbers

![image](https://github.com/user-attachments/assets/df0cbfe3-28eb-4245-9d50-c522b9a2166c)

![barchart2](https://github.com/user-attachments/assets/6c73f314-9175-42da-82b7-cc3655a3dade)
