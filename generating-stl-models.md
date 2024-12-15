# Overview
Under the openscad folder in the github repo there are directories for 4 models:

* Acorn User-port Adapter
* Charger
* Communicator
* Robot

To generate the required STL files use the following commands
```
cd acorn_userport_adapter
bash ./generate_openscad_files.sh
cd ../charger
bash ./generate_openscad_files.sh
cd ../communicator
bash ./generate_openscad_files.sh
cd ../robot
bash ./generate_openscad_files.sh
```

This will generate files under several directories (as required for each model):

* dxf (DXF files for use with KiCAD)
* stl (STL models for 3D printing)
* stl_support_enforcers (STL support enforcers to assist printing)
* svg (SVG diagrams)

