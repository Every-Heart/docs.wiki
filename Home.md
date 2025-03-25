# Every Heart - Technische Dokumentation

![blockuebersicht](https://github.com/user-attachments/assets/af24dfce-ce68-4c0f-ac47-5f0a1f779831)

[blockuebersicht.pdf](https://github.com/user-attachments/files/19458361/blockuebersicht.pdf)


## HDMI Matrix

### Hardware Setup

**Inputs:**

* 1: every-zp-01  
* 2: every-zp-02  
* 3: every-zp-03  
* 4: Live Cam  

**Outputs:**

* A: Beamer vorne  
* B: Dschungel  
* C: Stadt  

### MQTT Message format

8 Outputs (A-H) mapped to 8 Inputs (1-8). 

Example Payload: 

```
{
  "A":1,
  "B":2,
  "C":3,
  "D":4,
  "E":5,
  "F":6,
  "G":7,
  "H":8
}
```