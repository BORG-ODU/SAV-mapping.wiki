1. Decide on your classification schema, I am using the schema below. You can make your own, however, always make SAV subclass with values of 10 to 19, this is important in running the batch codes. You do not need to use all the classes on your schema, but having a master schema that you use instead of a new one for each site is useful for the future. I have several depths of SAV within some sites and they have different spectral characteristics, that is why I have three SAV subclasses. 
This schema file can be found in the project folder if you would like to use it. 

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

