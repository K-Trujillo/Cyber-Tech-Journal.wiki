# Class Lab 6-1
## Lab Description:
In this lab, we added a static NAT to an existing small network.

## Useful Commands:
- `interface [INTERFACE NAME] [NUMBER/NUMBER]`
- `ip address [IP ADDRESS] [SUBNET MASK]`
- `clock rate 64000`
- `bandwidth 64`
- `ip route [NETWORK ADDRESS] [SUBNET MASK] [GATEWAY ADDRESS]`: Sets the default route for the router
- `ip nat inside`: Define this for the private network (usually in fast ethernet)
- `ip nat outside`: Define this for the outside network (usually in serial)
- `ip nat inside source static [IP ADDRESS] [NAT ADDRESS]`: Sets the static rule for static NAT routing

## Screenshots:
### PC 1 Connections
<img width="702" height="687" alt="d1" src="https://github.com/user-attachments/assets/a769459b-45fa-4f4a-8d1c-994a64f37ab4" />

<img width="701" height="682" alt="d2" src="https://github.com/user-attachments/assets/220e3115-55ba-42e2-b3f3-01d7236773e5" />

<img width="697" height="682" alt="d3" src="https://github.com/user-attachments/assets/ce849bd7-c734-4e36-9bbf-bc92890513a6" />

### Router 1
<img width="597" height="362" alt="r1a" src="https://github.com/user-attachments/assets/df1cfde3-712a-490a-8bd0-d1ac98068cfe" />

<img width="505" height="326" alt="r1b" src="https://github.com/user-attachments/assets/c00cc8c4-656e-4d23-ba14-2f5d063a66a6" />

### Router 0
<img width="592" height="477" alt="r0a" src="https://github.com/user-attachments/assets/4fcdf5d2-ba16-4de3-97ef-da6eac237c14" />

<img width="652" height="277" alt="r0b" src="https://github.com/user-attachments/assets/072b3b0c-7c7d-486b-ab73-e8c86364857d" />


## Issues Encountered:
No issues were encountered during this lab. Connectivity worked correctly between the routers and end devices.

## Lab Questions:
### Things to consider

### Reflection

***