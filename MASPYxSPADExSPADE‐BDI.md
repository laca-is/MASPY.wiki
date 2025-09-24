# Hello-World

<table>
<tr>
<th>MASPY</th>
<th>SPADE</th>
<th>SPADE-BDI</th>
</tr>
<tr>
<td>
  
```Python
from maspy import *

class HelloAgent(Agent):
    @pl(gain,Belief("hello"))
    def func(self, src):
        self.print(f"Hello World!")
        self.stop_cycle()
 
if __name__ == "__main__":
    ag = HelloAgent(beliefs=Belief("hello"))
    Admin().start_system()
```
  
</td>
<td>

```Python
import spade

class HelloAgent(spade.agent.Agent):
    async def setup(self):
        print(f"Hello World!")

async def main():
    ag = HelloAgent("hello_{i}@localhost", "your_password")
    await ag.start()

if __name__ == "__main__":
    spade.run(main(), embedded_xmpp_server=True)
```

</td>
<td>

```Python
import spade 
from spade_bdi.bdi import BDIAgent 
          
# +hello(Msg) <-  "hello.asl" 
#   .print(Msg,X);
#   .stop_cycle.
            
async def main():
    ag = BDIAgent(f"Hello@localhost","pass","hello.asl")
    ag.bdi.set_belief("hello", "Hello World!")
    await ag.start(auto_register=True)
    await spade.wait_until_finished(ag)
    
if __name__ == "__main__":
    spade.run(main(), embedded_xmpp_server=True)
```

</td>
</tr>
</table>

# Send-Recv

<table>
<tr>
<th>MASPY</th>
<th>SPADE</th>
<th>SPADE-BDI</th>
</tr>
<tr>
<td>
  
```Python
from maspy import *

class Sender(Agent):
    @pl(gain, Goal("send_info", Any))
    def send_info(self, src, msg):
        self.print("Sending> {msg} to Receiver")
        self.send("Recv",achieve,Goal("recv_info",msg)) 
        self.stop_cycle()
  
class Receiver(Agent):
    @pl(gain, Goal("recv_info", Any))
    def recv_info(self, src, msg):
        self.print(f"Received: {msg} from {src}")
        self.stop_cycle()
        
if __name__ == "__main__":
    Sender(goals=Goal("send_info", "Hello"))    
    Receiver("Recv")
    Admin().start_system()
```
  
</td>
<td>

```Python
import spade    
from spade.agent import Agent 
from spade.behaviour import OneShotBehaviour 
from spade.message import Message    
from spade.template import Template           

class SenderAgent(Agent):
    async def setup(self):
        self.add_behaviour(self.InformBehav())
    class InformBehav(OneShotBehaviour):
        async def run(self):
            msg = Message(to=f"Receiver@localhost")   
            msg.set_metadata("performative", "inform") 
            msg.body = "Hello Wolrd"                   
            await self.send(msg)
            await self.agent.stop()

class ReceiverAgent(Agent):
    async def setup(self):
        template = Template()
        template.set_metadata("performative", "inform")
        self.add_behaviour(self.RecvBehav(), template)
    class RecvBehav(OneShotBehaviour):
        async def run(self):
            msg = await self.receive(timeout=4)
            print(f"Message received with content: {msg.body} from {msg.sender}")
            await self.agent.stop()

async def main():
    agR = ReceiverAgent(f"Receiver@localhost", "pass")
    await agR.start(auto_register=True)
    agS = SenderAgent(f"Sender@localhost", "pass")
    await agS.start(auto_register=True)
    await spade.wait_until_finished(agR)

if __name__ == "__main__":
    spade.run(main(), embedded_xmpp_server=True)
```

</td>
<td>

```Python
import spade
from spade_bdi.bdi import BDIAgent 

# !start.  "send.asl"
# +!start <-
#   ?receiver(X);
#   .print("sending a message to",X);
#   .send(X, achieve, hello("Hello World!")).

# +!hello(Msg)[source(Sender)] <- "recv.asl"
#   .print("Received",Msg,"from",Sender);
#   .stop_cycle.

async def main():
    agR = BDIAgent("receiver@localhost", "pass", "recv.asl")
    await agR.start()
    agS = BDIAgent("sender@localhost", "pass", "send.asl")
    agS.bdi.set_belief("receiver", agR.jid.bare)
    await agS.start()
    await spade.wait_until_finished(agR)
    
if __name__ == "__main__":
    spade.run(main(), embedded_xmpp_server=True)
```

</td>
</tr>
</table>

# Contract-Net

<table>
<tr>
<th>MASPY</th>
<th>SPADE</th>
<th>SPADE-BDI</th>
</tr>
<tr>
<td>
  
```Python
from maspy import *
from random import randint

class Initiator(Agent):
    def __init__(self, agt_name=None):
        super().__init__(agt_name)
        self.add(Goal("start"))
        self.idle_counter = -1

    @pl(gain, Goal("start"))
    def start(self, src):
        self.idle_counter = 0
        value = randint(15,30)
        self.add(Belief("half_value", value/2))
        self.print(f"Broadcasting value {value} to all participants")
        self.send(broadcast, tell, Belief("request_offer", randint(15,30)))
    
    @pl(gain, Goal("offer", Any), Belief("half_value", Any))
    def offer(self, src, offered_value, half_value):
        self.idle_counter = 0
        if offered_value < half_value:
            self.print(f"{src}'s offer ({offered_value}) refused")
            self.send(src, tell, Belief("offer_refused", offered_value))
        else:
            self.print(f"{src}'s offer ({offered_value}) accepted")
            self.send(src, tell, Belief("offer_accepted", offered_value))
    
    @pl(gain, Belief("negotiation_complete", Any))
    def negotiation_complete(self, src, value):
        self.idle_counter = 0
        self.print(f"{src} accepted ({value}). Negotiation complete")
    
    @pl(gain, Belief("negotiation_failed", Any))
    def negotiation_failed(self, src, value):
        self.idle_counter = 0
        self.print(f"{src} accepted ({value}) but had already negotiated")

class Participant(Agent):
    def __init__(self, agt_name=None):
        super().__init__(agt_name)
        self.idle_counter = -1
        self.best_offer = [500,""]
        self.add(Belief("max_value", randint(1,30)))
        self.add(Belief("Negotiating"))
    
    @pl(gain, Belief("request_offer", Any), [Belief("max_value", Any), Belief("Negotiating")])
    def request_offer(self, src, value, max_value):
        self.idle_counter = 0
        if value > 1.5 * max_value:
            self.print(f"Refusing {src}'s value ({value}) > {max_value}")
        else:
            offered_value = randint(10, value-5)
            self.print(f"Offering ({offered_value}) for {src}'s {value}")
            self.send(src, achieve, Goal("offer", offered_value))
    
    @pl(gain, Belief("offer_accepted", Any))
    def offer_accepted(self, src, value):
        self.idle_counter = 0
        if value < self.best_offer[0]:
            self.print(f"Received good value {value} from {src} < {self.best_offer}")
            self.best_offer = [value, src]
        else:
            self.print(f"Already accepted better value {value} > {self.best_offer}")
    
    @pl(gain, Belief("offer_refused", Any))
    def offer_refused(self, src, value):
        self.idle_counter = 0
        self.print(f"{src} rejected offer of {value}")

if __name__ == "__main__":
    [Initiator() for _ in range(5)]
    [Participant() for _ in range(15)] 
    Admin().start_system()
```
  
</td>
<td>

```Python
import spade  
from spade.agent import Agent  
from spade.behaviour import CyclicBehaviour, OneShotBehaviour  
from spade.message import Message 
from random import randint

class Initiator(Agent):
    def __init__(self, jid, password, prtcpnt, *args, **kwargs):
        super().__init__(jid, password, *args, **kwargs)
        self.prtcpnts = prtcpnt

    async def setup(self):
        print(f"[{self.name}] SellerAgent started.")
        self.add_behaviour(self.OfferBehaviour())
        self.add_behaviour(self.ResponseHandler())

    class OfferBehaviour(OneShotBehaviour):
        async def run(self):
            value = randint(15, 30)
            self.agent.half_value = value/2
            print(f"[{self.agent.name}] Sending value {value} to all participants")
            for prtcpnt in self.agent.prtcpnts:
                msg = Message(to=prtcpnt.jid)
                msg.set_metadata("perf", "request_offer")
                msg.body = str(value)
                await self.send(msg)

    class ResponseHandler(CyclicBehaviour):
        async def run(self):
            msg = await self.receive(timeout=5)
            if msg:
                reply = Message(to=str(msg.sender))
                reply.body = msg.body
                if int(reply.body) < self.agent.half_value:
                    reply.set_metadata("perf", "refused")
                else:
                    reply.set_metadata("perf", "accepted")
                print(f"{msg.sender} offer ({msg.body}) {reply.metadata['perf']}")
                await self.send(reply)

class Participant(Agent):
    def __init__(self, jid, password, *args, **kwargs):
        super().__init__(jid, password, *args, **kwargs)
        self.max_price = randint(1, 30)
        self.high_price = self.max_price*0.8
        self.best_price = [500,""]

    async def setup(self):
        print(f"[{self.name}] BuyerAgent started.")
        self.add_behaviour(self.BuyerBehaviour())

    class BuyerBehaviour(CyclicBehaviour):
        async def run(self):
            msg = await self.receive(timeout=10)
            if msg:
                value = int(msg.body)
                if msg.metadata["perf"] == "request_offer":
                    reply = Message(to=str(msg.sender))
                    reply.body = str(value)
                    if value > 1.5*self.agent.max_price:
                        print(f"[{self.agent.name}] Refusing {msg.sender}'s value {value} > {self.agent.max_price}")
                    else:
                        offered_value = randint(10, value-5)
                        reply.set_metadata("perf", "offer")
                        print(f"[{self.agent.name}] Offering {offered_value} for {msg.sender}'s ({value})")
                        await self.send(reply)
                elif msg.metadata["perf"] == "accept":
                    if value < self.agent.best_price[0]:
                        print(f"[{self.agent.name}] Received good value {value} from {msg.sender} < {self.agent.best_price}")
                        self.agent.best_price = [value, msg.sender]
                    else:
                        print(f"[{self.agent.name}] Already accepted better value {self.agent.best_price} > [{value},{msg.sender}]")
                elif msg.metadata["perf"] == "reject":
                    print(f"[{self.agent.name}] {msg.sender} rejected offer of {value}")

async def main():
    participants = []
    for i in range(4):
        participant = Participant(f"participant_{i}@localhost", f"participant{i}pass")
        await participant.start(auto_register=True)
        participants.append(participant)

    initiators = []
    for i in range(1):
        initiator = Initiator(f"initiator_{i}@localhost", f"initiator{i}pass", participants)
        await initiator.start(auto_register=True)
        initiators.append(initiator)

    await spade.wait_until_finished(initiators)

if __name__ == "__main__":
    spade.run(main(), embedded_xmpp_server=True)
```

</td>
<td>

```Python
import spade        
from spade_bdi.bdi import BDIAgent          
import random      

# !start.        "initiator.asl"
# +!start <-
#     ?request(Value);
#     ?participants(PList);
#     .print("Sending requests with value:",Value);
#     .send(PList, tell, request_offer(Value)).
#
# +!offer(Offered_value)[source(Src)] : half_value(Half_value) <-
#     if (Offered_value < Half_value){
#         .print(Src,"offer",Offered_value,"refused");
#         .send(Src, tell, offer_refused(Offered_value));
#     }else{
#         .print(Src,"offer",Offered_value,"accepted");
#         .send(Src, tell, offer_accepted(Offered_value));
#     }.

#  "participant.asl"
# +request_offer(Value)[source(Src)] : max_value(Max_Value) <-
#     if (Value > 1.5*Max_Value){
#         .print("Refusing",Src,"value (",Value,") >",Max_Value);
#     }else{
#         .random(X);
#         Offered_value = 10 + X*(Value-5);
#         .print("Offering (",Offered_value,") for",Src,Value);
#         .send(Src, achieve, offer(Offered_value));
#     }.
#
# +offer_accepted(Value)[source(Src)] : best_value(BV)<-
#     if (Value < BV){
#         .print("Received good value",Value,"from",Src,"<",BV);
#         -+best_value(Value);
#     }else{
#         .print("Already accepted better value",Value,Src,">",BV);
#     }.
#
# +offer_refused(Value)[source(Src)] <-
#     .print(Src,"rejected offer of",Value);
                  
async def main():
    participants = []
    partss = []
    for i in range(15):
        participant = BDIAgent("participant@localhost", "pass", "participant.asl")
        value = random.randint(1, 30)
        participant.bdi.set_belief("num_initiators", 5)
        participant.bdi.set_belief("best_value", 500 )
        participant.bdi.set_belief("max_value", value)
        await participant.start(auto_register=True)
        participants.append(participant.jid.bare)
        partss.append(participant)

    initiators = []
    for i in range(5):
        initiator = BDIAgent(f"initiator@localhost", "pass", "initiator.asl")
        value = random.randint(15, 30)/2
        initiator.bdi.set_belief("request", value)
        initiator.bdi.set_belief("half_value", value/2)
        initiator.bdi.set_belief("participants", tuple(participants))
        await initiator.start(auto_register=True)
        initiators.append(initiator)

    await spade.wait_until_finished(partss)
    
if __name__ == "__main__":
    spade.run(main(), embedded_xmpp_server=True)
```

</td>
</tr>
</table>