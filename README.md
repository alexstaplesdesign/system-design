<div align="center">

# CS255 System Analysis and Design
## DriverPass Project Reflection

</div>

DriverPass is a driving school run by an owner named Liam who wanted a web based system to help more people pass their DMV driving tests. The company offers training packages combining online practice tests, course content, and scheduled in car lessons with one of their ten vehicles. My job was to figure out what DriverPass needed, then design a system to support it, covering registration, payment, scheduling, and how the IT officer manages DMV updates and account access.

I did particularly well grounding the design in DriverPass's actual roles instead of generic labels. My class diagram started with a single generic User class, but that didn't reflect how the business works, since an owner, an IT officer, a secretary, and a customer all need different permissions. Rebuilding it around DriverPass specific classes made the design feel built for this company instead of dropped in from a template.

If I could revise one part, I'd flesh out the DMV update process more. My documents say DriverPass gets notified when the DMV changes its rules or practice questions, and staff apply that manually, but I never designed what happens after the notification lands. Who reviews it, how fast content needs to update, and how DriverPass confirms nothing slipped through. I'd build out that workflow instead of stopping at "a notification arrives."

I interpreted user needs by treating the interview transcript as the source of truth, instead of designing what I thought a driving school system should look like. When Ian mentioned wanting the system on the cloud so DriverPass didn't have to manage servers or backups, that shaped my technical requirements directly. A system that's well built but doesn't match how the client works just creates more problems down the road.

My approach starts with listening before building anything. I separate what the client says they want from what they actually need, and I lean on diagrams early to catch problems before they turn into rework. Going forward, I'd want to get more comfortable prototyping small pieces of a system early, since that gives a client something concrete to react to instead of imagining a system from a written description.
