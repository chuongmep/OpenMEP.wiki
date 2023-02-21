- You can use PythonScript with Open MEP, Example : 

```py
# Load the Python Standard and DesignScript Libraries
import sys
import clr
clr.AddReference('OpenMEP')
import OpenMEP
from OpenMEP.Element import Duct as d

OUT =dir(d)
```
![image](https://user-images.githubusercontent.com/31106432/220230630-7897acfb-547e-460b-b418-cf363f19ae6d.png)

- Example Create a Pipe With Node And Python Script :

``` py
# Load the Python Standard and DesignScript Libraries
import sys
import clr
clr.AddReference('OpenMEP')
import OpenMEP
from OpenMEP.Element import Pipe as p
systemType = IN[0]
pipeType = IN[1]
level = IN[2]
line = IN[3]
OUT = p.Create(systemType,pipeType,level,line)
```
![image](https://user-images.githubusercontent.com/31106432/220231259-93803152-9157-4280-818e-4beff68f02c8.png)
