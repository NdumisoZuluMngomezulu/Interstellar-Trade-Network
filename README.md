🚢 Interstellar Trade Network — Advanced Java OOP Assessment
Overview
In this assessment you will design and implement an Interstellar Trade Network System in Java.

The system manages trade stations across galaxies, including merchants, cargo ships, trade contracts, inventories, and docking hubs. Stations receive cargo requests, process trade agreements, assign docking bays, and manage supply shortages through specialized logistics centers.

This assessment is intentionally advanced and focuses heavily on:

Advanced OOP design

Encapsulation

Inheritance

Composition

Polymorphism

Abstract classes

Interfaces

Defensive copying

Validation

Exception handling

Collections (List, Map, Set, Queue)

State management

Enums

Aggregation vs composition

Unit testing

🎯 Learning Outcomes
By completing this assessment, you should demonstrate the ability to:

Design scalable object-oriented systems

Model real-world relationships using OOP

Apply inheritance and polymorphism correctly

Protect object integrity through encapsulation

Use Java collections effectively

Handle invalid data safely

Build maintainable and testable code

Create UML diagrams for complex systems

⏱️ Time Limit
4 Hours 30 Minutes

📋 Assessment Structure
Component	Weight	Recommended Time
Implementation	65%	3h
UML Diagram	20%	1h
Long Questions	15%	30m
🧮 Scoring
Coding Score = (tests passed / total tests) × 65%
UML Score = (marks earned / total UML marks) × 20%
Long Q Score = (marks earned / total marks) × 15%

Final Score = Coding Score + UML Score + Long Q Score
🌌 Scenario
The Galactic Council operates a large interstellar trading network connecting multiple planets.

Each trade station manages:

Cargo ships

Merchants

Trade contracts

Docking bays

Inventory storage

Fuel reserves

Shipment queues

Ships transport cargo between stations while merchants negotiate contracts for valuable resources.

Some shipments are urgent and require priority handling.

Docking hubs process arriving ships and assign them to available bays.

The system must ensure:

Resource validation

Cargo capacity limits

Proper state transitions

Defensive copying

Secure inventory management

🏗️ System Requirements
Part 1 — Core Classes
1. TradeStation
Represents a planetary trade station.

Fields
private final String stationId;
private String stationName;
private Map<String, Integer> inventory;
private Queue<TradeContract> pendingContracts;
private List<CargoShip> dockedShips;
private int fuelReserve;
Requirements
stationId cannot be null or blank

stationName cannot be blank

fuelReserve cannot be negative

Inventory quantities cannot be negative

Use defensive copying where appropriate

Required Methods
public void addInventory(String item, int amount)
public void removeInventory(String item, int amount)
public void addContract(TradeContract contract)
public void dockShip(CargoShip ship)
public void releaseShip(CargoShip ship)
public int getInventoryAmount(String item)
public Queue<TradeContract> getPendingContracts()
public List<CargoShip> getDockedShips()
2. CargoShip (Abstract Class)
Represents a ship transporting cargo.

Fields
private final String shipId;
private String captainName;
private int cargoCapacity;
private ShipStatus status;
private List<CargoItem> cargo;
Requirements
cargoCapacity must be greater than 0

Ship starts with status IDLE

Cannot exceed cargo capacity

Required Methods
public abstract double calculateFuelConsumption();

public void loadCargo(CargoItem item)
public void unloadCargo(CargoItem item)
public int getCurrentCargoWeight()
Ship Types
3. FreighterShip
Lower fuel consumption

Large cargo capacity bonus

4. MilitaryEscortShip
Higher fuel consumption

Can escort other ships

Has weapon strength field

5. CargoItem
Fields
private final String itemCode;
private String description;
private int weight;
private CargoType type;
Requirements
Weight must be positive

Description cannot be blank

6. TradeContract
Represents a trade agreement.

Fields
private final String contractId;
private Merchant merchant;
private Map<String, Integer> requestedResources;
private ContractPriority priority;
private ContractStatus status;
Requirements
Starts with status PENDING

Resource quantities must be positive

Contract cannot be processed twice

Required Methods
public void approve()
public void reject()
public void complete()
7. Merchant
Fields
private final String merchantId;
private String merchantName;
private Set<TradeContract> activeContracts;
Requirements
No duplicate contracts allowed

Merchant name cannot be blank

8. DockingHub
Manages docking bays.

Fields
private int totalBays;
private Queue<CargoShip> waitingShips;
private Map<Integer, CargoShip> occupiedBays;
Required Methods
public void requestDock(CargoShip ship)
public void processNextShip()
public void releaseBay(int bayNumber)
public int getAvailableBays()
🧬 Enums
ShipStatus
IDLE,
DOCKED,
TRAVELING,
UNDER_REPAIR
CargoType
FOOD,
MEDICAL,
TECHNOLOGY,
MINERALS,
WEAPONS
ContractPriority
LOW,
MEDIUM,
HIGH,
CRITICAL
ContractStatus
PENDING,
APPROVED,
REJECTED,
COMPLETED
⚠️ Validation Rules
Your system must throw appropriate exceptions when:

IDs are null or blank

Negative values are used

Cargo exceeds ship capacity

Inventory removal exceeds stock

Duplicate contracts are added

Invalid state transitions occur

Null objects are passed into methods

Use:

IllegalArgumentException
IllegalStateException
NoSuchElementException
where appropriate.

🧠 OOP Requirements
Your design MUST demonstrate:

Encapsulation
All fields private

Controlled access through methods

Inheritance
CargoShip → subclasses

Polymorphism
Fuel calculations differ by ship type

Composition
Stations contain ships/contracts/inventory

Defensive Copying
Collections returned from getters must not expose internal state.

Example:

return new ArrayList<>(dockedShips);
🧪 Part 2 — Unit Testing
You must create JUnit tests covering:

TradeStation Tests
Add/remove inventory

Invalid inventory removal

Dock/release ships

Queue handling

CargoShip Tests
Capacity enforcement

Cargo loading/unloading

Fuel calculation polymorphism

TradeContract Tests
Status transitions

Invalid transitions

Duplicate completion attempts

DockingHub Tests
Bay assignment

Queue processing

Bay release logic

📐 Part 3 — UML Diagram
Create a UML class diagram showing:

Classes

Fields

Methods

Relationships

Multiplicity

Inheritance

Composition

Aggregation

Enum usage

❓ Part 4 — Long Questions
Answer the following questions.

Question 1 — Composition vs Aggregation
Explain the difference between composition and aggregation.

Use examples from your system.

Question 2 — Defensive Copying
Why is defensive copying important?

Show an example where failing to use it could break the system.

Question 3 — Polymorphism
Explain how polymorphism is used in the ship hierarchy.

Why is it better than using large if statements?

Question 4 — State Management
Describe how contract status transitions are managed safely.

Why should invalid transitions throw exceptions?

⭐ Bonus Requirements (Optional)
Implement the following for bonus marks:

Priority Contract Processing
Contracts with CRITICAL priority should process before lower priorities.

Fuel Consumption Reports
Generate reports showing:

Total station fuel usage

Highest consuming ship

Average fuel usage

Serialization
Allow saving/loading stations to files.

📁 Suggested Project Structure
src/
├── main/
│   └── java/
│       └── trade/
│           ├── model/
│           ├── enums/
│           ├── exceptions/
│           └── service/
│
├── test/
│   └── java/
│       └── trade/
✅ Submission Requirements
Submit:

All Java source files

JUnit test classes

UML diagram (PDF/image)

Written answers document

🚫 Restrictions
You MAY NOT:

Use global/static mutable variables

Use public fields

Use arrays instead of collections

Ignore validation requirements

Hardcode outputs

📌 Assessment Notes
This assessment is intentionally difficult.

Focus on:

Clean class design

Strong validation

Proper relationships

Correct collection usage

Readable code

Defensive programming

Test coverage

Good luck 🚀
