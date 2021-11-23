# **Welcome to the ALMAGAL-in-Rome wiki!**


## Instruction to access ALMAGAL data


1. Install VPN and install config VPN file: stellarator_openvpn_remote_access_l3_tcp (ask Fabrizio De Angelis

2. Open VPN

3. connect to VirtualEcogal (ssh -X username@10.10.10.100)

4. enter in the folder: data2/intermediate_products/ALMAGAL/

   There are 2 useful folders here: 

   1. 2019.1.00195.L: this folder contains the data reduction images produced with the pipeline for each ALMA configuration SEPARATELY. It contains 1017 folders and it is organized in the following way: 
     “2019.1.00195.L/sources/XXXXX/” with XXXXX equal to the source_id as fixed in the ALMAGAL proposal (Hi-GASL+RMS ids).  In each source folder there are 1-3 other folders: calibrated; pipeline; images. Not always are all there, what it matters anyway is the “images” folder, where the fits files are stored. If present, within “images” you have three further folders: 7M, TM2 and TM1. In each of them (if present) you should find the fits files (sometimes stil in .tar version) of the desired source and array as produced by the CASA pipeline.

     _Example_:  you want to look at the fits file of source 58529, 7M only data. Once you log in into your virtualecogal account, the path is:

     “data2/intermediate_products/ALMAGAL/2019.1.00195.L/sources/58529/images/7M/”

   2. Cont_only_link: here is the folder with the continuum only data for *all* the available sources. Inside there are other folders: 7M, TM2, TM1, 7MTM2, and various other combinations. This structure is different from the previous one, but it allows you to access directly to all images (in fits format) for a specific continuum dataset. 

   _Example_: you want to look at the continuum images for the combined 7M+TM2 dataset. Your path is:

   “data2/intermediate_products/ALMAGAL/Cont_only_link/7MTM2/”


More folders are going to be created in the near future. The list of sources with available data for the various arrays and combinations are also going to be created in the near future

