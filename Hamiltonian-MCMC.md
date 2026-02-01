Source: https://www.youtube.com/watch?v=2zr7cMjltAI
<img width="1376" height="1026" alt="image" src="https://github.com/user-attachments/assets/b4bf7bea-e5aa-419f-83e5-23c22656dae9" />

We will talk about Hamiltonian Monte Carlo also known as Hybrid Monte carlo.
<img width="1764" height="1036" alt="image" src="https://github.com/user-attachments/assets/c6fb62be-542f-4103-aa11-7534a30bd5f8" />

The challenge is that efficiency of the exploration largely depends on the variants of the proposal. If the variants are two large, we give a big jump in the exploration space. But most of the regions it lands have low fitness so they are mostly rejected.

So we are stuck in two options 1) exploring too fast and getting rejected and 2) exploring too slow and not exploring enough. 

But we need sweet spot (in terms of variance) in between. Here the problem is shown in 2D. In higher dimensions the problem gets even worse. 

<img width="1428" height="776" alt="image" src="https://github.com/user-attachments/assets/53125c7c-e9dc-4932-923d-50340a48db46" />
<img width="2154" height="1152" alt="image" src="https://github.com/user-attachments/assets/ffec69d0-7c0d-45ce-9309-13754ae6c3aa" />
<img width="2136" height="1192" alt="image" src="https://github.com/user-attachments/assets/7e122f22-d792-4b85-815e-78805811df19" />

Hamiltonian Monte Carlo (HMC) not only incorporates gradient information, but also traverse distribution quickly as we see now. 

<img width="2128" height="1166" alt="image" src="https://github.com/user-attachments/assets/c8b738ad-efde-40ce-ba4e-6aa6cf948ebb" />

The first step is to apply negative log distribution to the distribution.
<img width="2184" height="1112" alt="image" src="https://github.com/user-attachments/assets/104725aa-a573-44eb-85f9-c84136173052" />
<img width="2128" height="1172" alt="image" src="https://github.com/user-attachments/assets/9d5a5790-0fda-4872-8d20-e021c3123cc8" />

Let's see this in action:
<img width="2080" height="1184" alt="image" src="https://github.com/user-attachments/assets/a3a5afad-5478-4ef7-a9dc-cc4ae36be316" />

Time :1:01