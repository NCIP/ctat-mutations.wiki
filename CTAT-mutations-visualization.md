> **CTAT-Mutations has been succeeded by [ctat-mutations-DV](https://github.com/MethodsDev/ctat-mutations-DV).** It calls variants with DeepVariant and supports Illumina, PacBio long-read and single-cell RNA-seq. This repository is no longer developed or maintained. New users should start with the [ctat-mutations-DV documentation](https://github.com/MethodsDev/ctat-mutations-DV/wiki).

Once the pipeline is successfully run, you will find an html page output named "igvjs_viewer.html". You can open this page in your favorite browser to view the report. This report is a self-contained igv.js page which uses Data URIs to store all relevant data within the html page.


Here is a preview:
<img src="https://media.giphy.com/media/8mvTnzOLoxUME4pcBd/giphy.gif" width="700"/>

![mut_view](imgs/mutation_view.png)

You can switch between mutations using table listed to inspect them individually:
<img src="https://media.giphy.com/media/4EEGR5AnryFuxenOHN/giphy.gif" width="700"/>
<img src="https://media.giphy.com/media/dAXwQNEDnTrY2ri1Ax/giphy.gif" width="700"/>



To explore dynamic interaction with an example CTAT-Mutations igvjs.html report file, download this file: [igvjs_report.html](https://github.com/NCIP/ctat-mutations/raw/master/example_igvjs/igvjs_viewer.html) by right-click, save-as.  Then open it up in your web browser.



>CTAT-Mutations visualizations are based on [igv-reports](https://github.com/igvteam/igv-reports).