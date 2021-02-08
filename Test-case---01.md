
![FileFolderStructure](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/FilesFolders.jpg)
Functions needed to generate the grain structures are perform a basic visualization are in A. rng is initialized to 1 for previously mentioned reasons. To write the results, a few folders are needed and a few may be generated. These are detailed now. B shows the parameters of the simulation written to simparameters folder. Results are written as data files and image files, as shown in C. D shows the details of the plots folder showing further subfolders, the names being self-explanatory. E shows subfolders in datafiles folder. The break up of E into E1 to E4 is indicated. E1 stores coordinate of all lattice sites, E2 stores the indices of the location of various second phase particles, E3 stores the indicies of characterized grain structure and E4 stores the evolving grain structure metadata in the form of state values. 

***

![02](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/2.jpg)
For total MCS of 2000, there will be 2000 temporal slices in the history of partition evolution, and all of them can be stored in PXO. Here, 4 such slices are written at an interval of 500. Green markers indicate the location of second phase particles which act as spatial partition pins, interpreted as Zener particles pinning the grain boundariues in a poly-crystal. Each partition is a unique grain and its color indicates the state to which the grain belongs to. These can be crystallite orientations also.

***

![03 and 04](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/3_4.jpg)
Function `Characterize_Grain_Structure_2D(..)` is used to identify individual grains and their grain boundaries. Not recommended for large MCS, low Vf and low q, as it can take a long time. Command line snapshot shows the results of characterizartion segregated into states and the grains belonging to that state. Grain area is the sum of areas of all the lattice site making up the grain. On the right, are shown the folders that the function creates upon successful execution


***

![04a](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/4a.jpg)
Explanations for this figure

***

![05](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/5.jpg)
Explanations for this figure

***

![06](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/6.jpg)
Explanations for this figure

***

![07](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/7.jpg)
Explanations for this figure

***

![08](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/8.jpg)
Explanations for this figure

***

![09](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/9.jpg)
Explanations for this figure

***

![10](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/10.jpg)
Explanations for this figure

***

![11](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/11.jpg)
Explanations for this figure

***

![12](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/12.jpg)
Explanations for this figure

***

![13](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/13.jpg)
Explanations for this figure

***

![14](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/14.jpg)
Explanations for this figure

***

![15](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/15.jpg)
Explanations for this figure

***

![16](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/16.jpg)
Explanations for this figure

***

![17](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/17.jpg)
Explanations for this figure

***

![summary](https://github.com/SunilAnandatheertha/PXO/blob/main/Test_Cases/PXO_TestCases_01/summary.jpg)
Explanations for this figure

***
