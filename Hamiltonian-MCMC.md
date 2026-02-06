#Source: https://bayesianbrad.github.io/posts/2019_hmc.html

## Teacher C
<img width="1772" height="902" alt="image" src="https://github.com/user-attachments/assets/e580b52d-b22c-4fc3-a279-c59ab11155c9" />
<img width="1718" height="602" alt="image" src="https://github.com/user-attachments/assets/71897b7f-bb3b-4c97-bff3-ed8c7dde2663" />

<img width="1978" height="1064" alt="image" src="https://github.com/user-attachments/assets/c70c26f4-d90c-4f23-960a-cc71e1fbd8f8" />
<img width="1320" height="566" alt="image" src="https://github.com/user-attachments/assets/afc48251-c2aa-440c-a048-fd35a15d470d" />
<img width="1736" height="980" alt="image" src="https://github.com/user-attachments/assets/a65670b7-2b83-4c18-a576-5ef4db15643f" />
<img width="1596" height="818" alt="image" src="https://github.com/user-attachments/assets/5b60d9a6-525e-4030-85bc-43e6d2e1cce0" />
<img width="1204" height="766" alt="image" src="https://github.com/user-attachments/assets/18dc4950-9c35-4543-b215-52660b303fc0" />
<img width="1022" height="856" alt="image" src="https://github.com/user-attachments/assets/04fd75fe-5dc7-4d35-a843-38fc4fcad3b8" />
<img width="1242" height="1090" alt="image" src="https://github.com/user-attachments/assets/d1142023-5844-4d51-9eb6-3ae4a2c812fb" />

<img width="1806" height="1278" alt="image" src="https://github.com/user-attachments/assets/a685f23c-16de-4b95-bcda-571d5b7dca7c" />

<img width="1824" height="1194" alt="image" src="https://github.com/user-attachments/assets/a8f29d71-a0a8-4238-86bf-f072fc90981b" />

<img width="1314" height="694" alt="image" src="https://github.com/user-attachments/assets/dbef9ed4-834a-4ba6-9fa5-8cc4d7ed467c" />
<img width="1614" height="446" alt="image" src="https://github.com/user-attachments/assets/72ffabee-9c34-4022-8091-f106581124c9" />
<img width="992" height="882" alt="image" src="https://github.com/user-attachments/assets/e39ffacb-5d1e-452f-980c-1b3e05947753" />
<img width="1384" height="678" alt="image" src="https://github.com/user-attachments/assets/21ab1a92-5ea4-4125-8da5-423012582f35" />
<img width="1710" height="420" alt="image" src="https://github.com/user-attachments/assets/cd4633b7-38a3-4458-a36f-0623e272a9b3" />

# Source: https://mc-stan.org/docs/2_21/reference-manual/hamiltonian-monte-carlo.html

<img width="1880" height="980" alt="image" src="https://github.com/user-attachments/assets/15e1148e-d31a-46a3-8b30-3eb17a9d1461" />
<img width="1862" height="758" alt="image" src="https://github.com/user-attachments/assets/d2df8948-a157-4091-aab4-0f9f6738d4aa" />

<img width="1870" height="916" alt="image" src="https://github.com/user-attachments/assets/0539e78a-63fb-495e-8160-770094f6de22" />
<img width="1804" height="964" alt="image" src="https://github.com/user-attachments/assets/6f5c5bf3-8184-46af-836a-6a1f29b9fc73" />
<img width="1706" height="310" alt="image" src="https://github.com/user-attachments/assets/5af84bbd-b4de-4db6-816b-a075ecfe31c9" />
<img width="1848" height="1322" alt="image" src="https://github.com/user-attachments/assets/5321ef05-6c4c-49f3-a428-9dfac02ea692" />
<img width="1828" height="658" alt="image" src="https://github.com/user-attachments/assets/89e71502-1555-45d5-b3f9-e0f92d857ea4" />


<img width="1800" height="478" alt="image" src="https://github.com/user-attachments/assets/e656eb66-ae23-4837-9db4-59a1acc9d1a2" />
<img width="1860" height="898" alt="image" src="https://github.com/user-attachments/assets/b7480a73-c0e1-4e41-ada8-e7ef5a7add3f" />
<img width="1296" height="682" alt="image" src="https://github.com/user-attachments/assets/6b3668d8-0fc6-433a-a739-a982641d1920" />
<img width="1210" height="890" alt="image" src="https://github.com/user-attachments/assets/4286792e-b6f9-417e-ab4c-89f59169a9cc" />
<img width="1242" height="750" alt="image" src="https://github.com/user-attachments/assets/923abc12-d012-462f-a01f-ba29f6bc9f04" />
<img width="1786" height="1016" alt="image" src="https://github.com/user-attachments/assets/3e5963ca-2293-45cd-99be-a3ba742584bb" />

# Source: https://www.youtube.com/watch?v=2zr7cMjltAI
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

In this animation, we start with target distribution.

Using a negative log:
<img width="2142" height="1086" alt="image" src="https://github.com/user-attachments/assets/1a521d31-af5a-483c-af9d-41832a931102" />

Next we put a ball in the some place of the surface:
<img width="1836" height="1158" alt="image" src="https://github.com/user-attachments/assets/a899e1eb-294a-45d3-bf41-4e986fc08c1d" />

If we release it and assume there is no friction, this is the path the ball would take as it moves through the system:
<img width="1660" height="1140" alt="image" src="https://github.com/user-attachments/assets/aa9c80b1-0e26-4793-887f-55e9aac69cfc" />
<img width="1574" height="1148" alt="image" src="https://github.com/user-attachments/assets/b2b5af54-def9-42d0-988d-e0e4b98ee80a" />
<img width="2036" height="1118" alt="image" src="https://github.com/user-attachments/assets/bf05c9c3-f46c-4a45-875e-2b62611d5870" />
<img width="1942" height="1078" alt="image" src="https://github.com/user-attachments/assets/b676cbdb-cf15-424c-a66e-2ebbe54e7d2d" />

In an ideal frictionless surface, the total energy is equal to potential energy plus kinetic energy.
<img width="1928" height="1080" alt="image" src="https://github.com/user-attachments/assets/c21dade0-e689-4a55-b18d-a4d0c8ca8b86" />

When potential energy is high, kinetic energy must be low and vice versa. 

In this animation, you see how both the state x and momentum m change as the ball is moving through the negative log f of x which is denoted here as capital P(x). P stands for potential. You can see momentum is highest when p(x) is lowest
<img width="1954" height="1014" alt="image" src="https://github.com/user-attachments/assets/0feb5948-afb2-48f3-bb66-6ab2e51e1b83" />

<img width="1910" height="1080" alt="image" src="https://github.com/user-attachments/assets/41898fcc-0a54-4827-ba75-984675feba2a" />
<img width="1950" height="872" alt="image" src="https://github.com/user-attachments/assets/c8ee2396-5c91-4fa3-90b7-5e2c4d680db9" />

<img width="1980" height="890" alt="image" src="https://github.com/user-attachments/assets/f5d39f85-548d-47cb-942d-73d37b620c30" />

<img width="1980" height="890" alt="image" src="https://github.com/user-attachments/assets/3ac93c54-1c1f-4ebe-b246-3ff79a336764" />


<img width="1944" height="1076" alt="image" src="https://github.com/user-attachments/assets/022c6511-2b36-4b69-bfe9-bf100e30d01e" />
<img width="1944" height="1076" alt="image" src="https://github.com/user-attachments/assets/51bb4ca5-0118-4d52-8f8f-a7a3293e74a2" />
This may look terrifying but it only says position is changed by momentum and momentum is changed by position.
By applying the chain rule of differentiation, the system can conserve total energy.
<img width="1932" height="1046" alt="image" src="https://github.com/user-attachments/assets/eec8e1fe-ce4a-4ce4-b8f7-de20d29c07a3" />

Let's see a simple example:
<img width="1942" height="1066" alt="image" src="https://github.com/user-attachments/assets/212979f3-6447-4c94-b54c-003424fe9a15" />


Time:4:44