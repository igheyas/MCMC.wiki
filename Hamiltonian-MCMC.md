Source: https://www.youtube.com/watch?v=2zr7cMjltAI
<img width="1376" height="1026" alt="image" src="https://github.com/user-attachments/assets/b4bf7bea-e5aa-419f-83e5-23c22656dae9" />

We will talk about Hamiltonian Monte Carlo also known as Hybrid Monte carlo.
<img width="1764" height="1036" alt="image" src="https://github.com/user-attachments/assets/c6fb62be-542f-4103-aa11-7534a30bd5f8" />

The challenge is that efficiency of the exploration largely depends on the variants of the proposal. If the variants are two large, we give a big jump in the exploration space. But most of the regions it lands have low fitness so they are mostly rejected.

So we are stuck in two options 1) exploring too fast and getting rejected and 2) exploring too slow and not exploring enough. 

But we need sweet spot (in terms of variance) in between. Here the problem is shown in 2D. In higher dimensions the problem gets even worse. 

<img width="1428" height="776" alt="image" src="https://github.com/user-attachments/assets/53125c7c-e9dc-4932-923d-50340a48db46" />

Time :1:01