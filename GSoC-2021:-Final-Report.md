# Implement 3D Scene Visualization Support using Potree and Integrate with MapMint
## Google Summer of Code 2021
- **Student** 
     - Aryan Kenchappagol
- **Mentors** 
     - Sittichai Choosumrong
     - Fenoy Gerald
     - Venkatesh Raghavan
     - Rajat Shinde
     - Samuel Souk aloun 
- **Organization** 
     - OSGeo
- **Developer Community**
     - ZOO-Project

## Abstract:
MapMint is a web-based Geographic Information System (GIS), which is designed to
facilitate Spatial Data Infrastructure (SDI) deployment. In order to make use of the
spatial information in an efficient and flexible way, the Spatial Data Infrastructure (SDI),
geographic data, metadata, tools and the users are connected through a framework in
an interactive manner. Users can build their own maps and web-applications as
MapMint combines various different softwares in a complete and coherent web mapping
platform. These web-services are built on top of the ZOO-Project.


The ZOO-project is a Web Processing Service (WPS) whose implementation is done
using C, Python and JavaScript. The ZOO Project allows individuals and groups to
create new and innovative web services and applications. It is very flexible in terms of
data input and output so as to process any kind of data stored locally or accessed from
databases and remote servers. Most importantly this excels in processing of data and
integrates new or existing spatial data infrastructures as it communicates with web
servers and can integrate web mapping clients.
Speaking about MapMint, it allows various tasks related to the implementation of SDI
from a modular and user friendly administration interface. Thus users can -
- Import/Store and raster the GIS data
- Compose and save maps in the form of projects
- Configure and run a cartographic portal

## Changes throughout the Project

- MapMint Installation with Ansible Scripts: Created [Pull Request](https://github.com/mapmint/ansible-roles/pull/10) on MapMint Ansible Roles to adapt change in the r-cran.yml file needed and which is necessary to access the MapMint instance. This PR is in accordance with the ever updating proxy versions of r-cran packages on this site: https://cran.r-project.org/src/contrib/. Earlier the python script [update_r-cran_version.py](https://github.com/mapmint/ansible-roles/blob/gsoc/osgeolive/update_r-cran_version.py) ensured the automation of the newer version of e[0-9].tar.gz and classInt.tar.gz files. 

- Tested the installation on OSGeo Live 13 and Ubuntu 20.04 Operating Systems and created a documentation for the same. [Link](https://github.com/aryanxk02/mapmint/wiki/Setting-up-MapMint) to setting up instance step by step with information on Prerequisites and commands to be followed.

- [Visualization of Models](https://github.com/aryanxk02/mapmint/blob/3d-support/GSoC-21/uploads/app.js) - imagery, terrain, 3D Buildings , point clouds, photogrammetry datatypes considered as assets, is done with Generalized Cesium API script with iON Dashboard. The supportive formats include but not limited to 3DTiles, glTF, IMAGERY, quantized-mesh, CZML datasets, KML, KMZ, GeoJSON and so on.

- A much easier way with which MapMint instance can be accessed/setup on your machine is by pulling the official Docker Image from Docker Hub. This [documentation](https://github.com/aryanxk02/mapmint/wiki/Setup-MapMint-and-ZOO-Project-using-Docker) enables users to follow the steps needed to achieve the same, including - setting up environment, pulling images from Docker Hub, cloning Repositories followed by Building the images pulled. This provides an easy mechanism for accessing the instance on the working OS relatively as compared to ansible scripts.

- Switched to [ThreeJS](https://threejs.org/) to implement Featured Demos presently which has four different dynamically loaded models. Locally these files don't load because of their dynamic content so a Live Server suits best for this purpose. These models are completely built on [ThreeJS](https://threejs.org/) considering its efficiency in rendering 3D models of various types namely - glTF, obj along with mtl format for adding mesh and texture on these models to realistic view purposes. Here's the link to the [source code](https://github.com/aryanxk02/mapmint/tree/3d-support/GSoC-21/3D-support/website) to refer to. The video for the corresponding output can be accessed from [here](https://drive.google.com/file/d/1alR6yKINfcxrBJytY8ATRNijDMi_WaLK/view).

- The What, How, Why for all the Featured Demos present; can be accessed from this documentation. The [Related Link](https://github.com/aryanxk02/mapmint/wiki/Featured-Demos:-ThreeJS) to be followed where the entire setting up of ThreeJS on which the models are developed can be found right from setting up the environment, importing modules, creating scene along with different parameters involved in the schema, etc.


- Integrating with MapMint: Implemented a switcher tab after some tweaks inside the codebase and integrated the above necessary changes. This includes making changes to the Skeleton Files present inside templates directory. The skeleton files can be accessed from [here](https://github.com/aryanxk02/mapmint/tree/3d-support/GSoC-21/Ubuntu-20.04/skeleton).

- Appended the necessary volumes under [docker-compose.yml](https://github.com/aryanxk02/mapmint/blob/3d-support/GSoC-21/Ubuntu-20.04/docker-compose.yml) to store the above changes made inside the codebase. The [visualize_bs.tmpl](https://github.com/aryanxk02/mapmint/blob/3d-support/GSoC-21/Ubuntu-20.04/visualize_bs.tmpl) based on cheetah templating system and ZOO-Services includes the script for the same.

- During the entire GSoC, I encountered multiple unexpected errors while setting up different development environments and writing code. Although stackoverflow and mentor discussion helped overcome the same I kept a track of resolved errors and their corresponding links in a google sheet of whose link can be accessed [here](https://github.com/aryanxk02/3D-Visualization-Support/wiki/GSoC:-Resolved-Error-Links). 

## MapMint before GSoC 2021
- Capable of processing georeferenced imagery data. Its key highlights corresponding to this project includes the support to rendering GIS data with OpenLayersMap two dimensionally.

## Future Opportunity:
- What I see from The [Template](https://github.com/aryanxk02/mapmint/blob/3d-support/GSoC-21/3D-support/Source/renderModels.js) is that it needs to access the fetched data with a new volume created inside the docker-compose.yml file. The file should be integrated within the /var/www/html location.

## Related Links:
- [User Wiki Page](https://wiki.osgeo.org/wiki/User:Aryankenchappagol)
- [Project Page](https://wiki.osgeo.org/wiki/GSoC_2021_Implement_3D_scene_visualization_support_using_Potree_and_integrate_with_MapMint)
- [MapMint](https://github.com/mapmint/mapmint)
- [ZOO-Project](https://github.com/ZOO-Project/ZOO-Project)
- [Google Sheet](https://docs.google.com/spreadsheets/d/1t6MB4tBAMTeJn8DOuCzEXoD_Aa4bZa86CLjAL7yh_WY/edit?usp=sharing)
- [Featured Demos](https://drive.google.com/file/d/1alR6yKINfcxrBJytY8ATRNijDMi_WaLK/view?usp=sharing)
## Mailing List Reports
- [Report Week 1](https://github.com/aryanxk02/mapmint/wiki/Report-Week-1)
- [Report Week 2](https://github.com/aryanxk02/mapmint/wiki/Report-Week-2)
- [Report Week 3](https://github.com/aryanxk02/mapmint/wiki/Report-Week-3)
- [Report Week 4](https://github.com/aryanxk02/mapmint/wiki/Report-Week-4)
- [Report Week 5](https://github.com/aryanxk02/mapmint/wiki/Report-Week-5)
- [Report Week 6](https://github.com/aryanxk02/mapmint/wiki/Report-Week-6)
- [Report Week 7](https://github.com/aryanxk02/mapmint/wiki/Report-Week-7)
- [Report Week 8](https://github.com/aryanxk02/mapmint/wiki/Report-Week-8)
- [Report Week 9](https://github.com/aryanxk02/mapmint/wiki/Report-Week-9)
- [Report Week 10](https://github.com/aryanxk02/mapmint/wiki/Report-Week-10)