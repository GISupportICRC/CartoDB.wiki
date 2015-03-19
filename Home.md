The scripts for export to CartoDB are stored on Test in the folder:
D:/Projects/Geoportal/Scripts/ExportTasks/CartoDB2Zip
The script ToShpToZip has three parts. First, it projects specified layers from the SDE to
WGS84 and stores them in
D:/Projects/Geoportal/Server Objects/Data/CartoDB/CartoDB.gdb. Each layer has its
previous name with the extension _EPSG4326.
In a second step, all feature classes in the CartoDB.gdb (not only those extracted from the
SDE) are converted to shapefiles and stored in the folder …/Data/CartoDB/toZip. The names
remain the same.
In a last step all shapefiles that exist within the toZip-folder are written to a zip archive
where each shapefile (shp + dbf + prj +…) gets one archive of the same name. The zip-files
are stored in
C:/Program Files/Apache Software Foundation/Tomcat 7.0/geoportalmd/cartoDB. This is the
folder that then needs to be synchronized with CartoDB.
This script is scheduled to run once per day at 12am (midnight). Each time the existing data
of the same name is overwritten. This also means that in case an error occurs in the script
the older folder will still exist and hence cartoDB will synchronize with that older version of
the zip-file.
