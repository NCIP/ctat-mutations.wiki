> **CTAT-Mutations has been succeeded by [ctat-mutations-DV](https://github.com/MethodsDev/ctat-mutations-DV).** It calls variants with DeepVariant and supports Illumina, PacBio long-read and single-cell RNA-seq. This repository is no longer developed or maintained. New users should start with the [ctat-mutations-DV documentation](https://github.com/MethodsDev/ctat-mutations-DV/wiki).

1. Git clone Galaxy by following instructions [here](https://galaxyproject.org/admin/get-galaxy/).
2. cd </path/to/galaxy>
3. Configure Galaxy (config/galaxy.yml) with settings below:
   1. admin_users: <your email_id>
   2. conda_prefix: </valid/path/>
   3. conda_auto_install: true
   4. conda_auto_init: true
4. Run Galaxy:
    `sh run.sh`
5. Register and login with your admin email id used in config/galaxy.yml as below:
![Register](imgs/register.png)
6. Go to the Admin tab on the top panel
7. Select Install new tools and select Galaxy Tool Shed
![New_tools](imgs/new_tools.png)
8. Search for ctat_mutations and install it
![install](imgs/install_mutations.png)
9. Similarly install ctat_genome_annotations_data_manager
![data_mgr](imgs/ctat_data_mgr.png)
10. Next download to ctat_mutations data resource on your server/machine, click on Local Data (under Admin Tab). Under Data Manager Tools select CTAT annotations Data Manager and fill the form as below (this may take a while):
![local_data](imgs/local_data.png)
![data_mgr_form](imgs/mutations_data_mgr_form.png)
11. If install and download was a success then upload a BED file using the Get Data tool. Some test data is available here.
12. Run the ctat-mutations tool, leave all settings to default and select required genome. 
![form](imgs/ctat_mutations_form.png)
13. In the right side history panel you will notice a number of outputs including cancer variants and BAM file generated.
