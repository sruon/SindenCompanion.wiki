# Teknoparrot
## House of the Dead: Scarlet Dawn
Release: Arcade Punks
```yaml
        paths:
          - Hodzero-Win64-Shipping.exe+0329C400,0x30,0xE10,0x134 # Player 1
          - Hodzero-Win64-Shipping.exe+0329C400,0x30,0xE10,0x634 # Player 2
        type: byte
        match:
          0x0: "Auto_Fast" # Default Machine gun
          0x15: "Single_Strong" # Shotgun
          0x16: "Single" # MGM 700
          0x12: "Auto_Fast" # Machine gun ex
          0x13: "Auto_Fast" # Gatling gun
          0x9: "Single" # Laser
          0x18: "Single" # Heat Ray
          0x7: "Single" # Hand Grenade
          0x5: "Single" # Grenade Launcher
          0x3: "Single" # Incendiary Gun
          0xB: "Single" # Rocket launcher
          0x19: "Single" # Energy cannon
          0x1A: "Single" # SW cannon
          0x1C: "Single" # Shield
```

# Steam
## Dead Containment
Release: Demo v0.4.0

```yaml
        paths:
          - DeadContainment-Win64-Shipping.exe+04AAF978,0x0,0x110,0x2F0,0x2E8
        type: byte
        match:
          0x0: "Single" # Not sure
          0x1: "Single" # Single fire
          0x2: "Auto_Fast" # Auto fire
```
# PC
## Assault Cube (easy for testing)
Release: v1.3.0.2
```
        paths: 
          - ac_client.exe+0x0018AC00,0x364,0x4
        type: byte
        match: 
          0x0: "Single" # Knife
          0x1: "Single" # Glock
          0x6: "Auto_Fast" # AR
          0x7: "Single" # Sniper
```