### Onboarding

Sequence diagram for onboarding process:

```mermaid
sequenceDiagram
    participant Brain
    participant Scanner
    participant Cube

    Note over Scanner: Idle mode (waiting for RFID)
    Scanner->>Scanner: Led's on in Yellow
    Cube->>Scanner: Cube is put on the Scanner
    Scanner->>Brain: Cube detected (RFID scanned)
    Brain->>Brain: Register Cube (Player) for this Game
    Brain->>Cube: Message success
    Cube->>Cube: Start breathing green (for three seconds)
    Brain->>Scanner: Message success
    Scanner->>Scanner: Blink green 3 times and then turn Yellow again
    Note over Scanner: Idle mode (waiting for RFID)

    Note over Cube: After 10 seconds...
    Cube->>Cube: Stop breathing
