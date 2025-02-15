### Onboarding

Sequence diagram for onboarding process:

```mermaid
sequenceDiagram
    participant Brain
    participant Scanner
    participant Cube

    Scanner->>Scanner: Idle mode (waiting for RFID) - Color: Yellow
    Cube->>Scanner: Cube is put on the Scanner
    Scanner->>Brain: Cube detected (RFID scanned)
    Brain->>Brain: Register Cube (Player) for this Game
    Brain->>Cube: Message success
    Cube->>Cube: Start breathing green (for three seconds)
    Brain->>Scanner: Message success
    Scanner->>Scanner: Blink green 3 times and then turn Yellow again (waiting for next cube)

    Note over Cube: After 5 seconds...
    Cube->>Cube: Stop breathing
    Cube->>Cube: Turn lights off
