## https://github.com/ashishps1/awesome-low-level-design/blob/main/solutions/java/src/atm

### Entity: CashDispenser
- to dispense cash
- it uses chain like linked list, where earch node is reposible for below opeations
  - boolean canDispense(int cash)
  - void dispense(int cash)
  - setNextDispenserNode( dispese node)

  - so we make interface for this node, and we make class implenting it
  - in real life work of node is same, but if we want diff kind of behaviour we can create new class implementing from Dispense interface so this new will also provide the same functinality
  - so net to net, condier Linked List
  - where each node is repretned by ingterface Dispense, we make class out of it like NoteDIspenser100(100,NoOfNotes)
  - and entity CashDispenser has head of this liked list, which is of type interface (so in case in future if we need to change the NodeDispenser100 behavior we can create new class from interface, so it follows **D — Dependency Inversion Principle from SOLID and also Open/close priciple**
 
<img width="3854" height="3218" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/114fb859-20fa-4626-b113-6d4512415462" />

<img width="866" height="677" alt="image" src="https://github.com/user-attachments/assets/339f7b78-d17b-4bc4-925a-da40989cd0dd" />


