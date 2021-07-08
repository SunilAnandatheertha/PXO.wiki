Currently, no installation is needed for PXO. However, a package manager will be made in future. Follow the below instructions to use all capabilitites of Poly-XTAL Operations

1. Download the codebase
2. Unzip it
3. Make the unzipped root folder as present working directory in MATLAB. You could also add its sub-folders to MATLAB path list, if you feel it necessary, but is not required as of now.
4. PXO should be able to automatically create the necessary folders inside the `pwd` if they dont exist. But, if for some reasons, MATLAB returns errors (which may be due to different versions of MATLAB or even different operating systems, or due to any other factors), then you could create these folders manually and proceed further. In such cases, make sure you have the following folders in the present working directory:
* simulation parameter folders: `..\PXO_root_folderName\simparameters`
* ..\PXO_root_folderName\results root folder: `..\PXO_root_folderName\results`
* ..\PXO_root_folderName\results\graphics folders: 
```
`..\PXO_root_folderName\results\plots`
`..\PXO_root_folderName\results\CNT`
`..\PXO_root_folderName\results\plots\grainsize`
`..\PXO_root_folderName\results\plots\microstructure_gbonly`
`..\PXO_root_folderName\results\plots\microstructure_plain`
`..\PXO_root_folderName\results\plots\microstructure_withgb`
`..\PXO_root_folderName\results\plots\XTal_2D_Visualizaiton__V2_0`.
```
* ..\PXO_root_folderName\results\datafiles folders: 
```
`..\PXO_root_folderName\results\datafiles\CTF_FILES_MCSTIME_SLICES`
`..\PXO_root_folderName\results\datafiles\statematrices`
`..\PXO_root_folderName\results\datafiles\e`
`..\PXO_root_folderName\results\datafiles\e\cntele`
`..\PXO_root_folderName\results\datafiles\e\slspce`
`..\PXO_root_folderName\results\datafiles\coordinates`
`..\PXO_root_folderName\results\datafiles\graindata`
`..\PXO_root_folderName\results\datafiles\graindata\grainsizes`
`..\PXO_root_folderName\results\datafiles\graindata\Qgrainelements`
`..\PXO_root_folderName\results\datafiles\graindata\grainboundarye`
`..\PXO_root_folderName\results\datafiles\graindata\grainelements`
```