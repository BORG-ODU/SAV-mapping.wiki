1. Decide on your classification schema, I am using the schema below. You can make your own, however, always make SAV subclass with values of 10 to 19, this is important in running the batch codes. You do not need to use all the classes on your schema, but having a master schema that you use instead of a new one for each site is useful for the future. I have several depths of SAV within some sites and they have different spectral characteristics, that is why I have three SAV subclasses. 
This schema file can be found in the project folder if you would like to use it. 
https://github.com/BORG-ODU/SAV-mapping/blob/main/MasterSchema_Hill_8_30_2024.ecs

Instructions are below for constructing your own schema

| Master Class            | Subclass               | Class Value |
|--------------------------|------------------------|-------------|
| Submerged vegetation     |                        | 10          |
|                          | DeepSAV               | 11          |
|                          | SubmergedSAV          | 12          |
|                          | EmergentSAV           | 13          |
|                          | BenthicAlgae          | 14          |
| Submerged Unvegetated    |                        | 20          |
|                          | Sand                  | 21          |
|                          | Mud                   | 22          |
| Optically deep           |                        | 30          |
|                          | Deepwater             | 31          |
|                          | ShallowTurbid         | 32          |
|                          | SuspendedSediment     | 33          |
|                          | BlackWater            | 34          |
| Terrestrial              |                        | 40          |
|                          | Marsh                 | 41          |
|                          | Beach                 | 42          |
|                          | TerrestrialVegetation | 43          |
|                          | Urban                 | 44          |
| Other                    |                        | 50          |
|                          | Glint                 | 51          |
|                          | Cloud                 | 52          |

2. With your image selected in the drawing panel on left, click on Imagery on the top toolbar, then Classification tools, then Training samples manager. You will see a new window open on the right.

![wiki14](https://github.com/user-attachments/assets/d1d97005-0c9a-4dd0-8b8e-089b2340acfd)

3. If you want to use an existing schema then click on Browse to existing schema and open the file.

![wiki15](https://github.com/user-attachments/assets/aa1dfa05-daea-423e-9bc0-826c01be6eef)

4. You will see the schema open with all the classes included.

![wiki16](https://github.com/user-attachments/assets/be0e18d7-eb94-45d0-be8f-d753e8aba1af)

5. If you want to make your own schema then click on create new schema

![wiki17](https://github.com/user-attachments/assets/f89df42f-2da5-48be-bef9-9d349dbccbfe)

6. The click on the green + sign, that will add a new class to your schema.

![wiki18](https://github.com/user-attachments/assets/9f3e465a-9670-4e01-84a0-0bd678801bd8)

7. Fill in name and a value that you want to give that class.

![wiki19](https://github.com/user-attachments/assets/f5657147-37f3-49fd-bd47-740a35c1da11)

8.If you want to add a subclass then make sure your class is highlighted before you click on the green + sign.

![wiki20](https://github.com/user-attachments/assets/22441c63-6cb2-444c-bd12-e19a3febe4bb)

9. Continue until you have finished your schema. DON'T FORGET TO SAVE IT!!
