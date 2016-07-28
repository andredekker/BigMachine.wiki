The design of the Big Machine is still very much work in progress. Some current design ideas with pros and cons are given below. 

# Cancer Research Informatics Platform
_Extracted from a poster by Prateek Dwivedi_  
The Cancer Research Informatics Platform (CRIP) is an initiative of the [[Princess Margaret Clinical Informatics Core|https://github.com/andredekker/BigMachine/wiki/Princess-Margaret-Clinical-Informatics-Core]] 

The goal of the Clinical Informatics Research Platform (CIRP) is to provide a data environment for storage, browsing and retrieval of patient information and associated research data. All of the clinical data is stored in CIRP by default in a protected environment with privacy and security measures in place. 

## Design considerations
[[https://cloud.githubusercontent.com/assets/2337314/17225644/ccb921e8-54d3-11e6-8ada-d27d9f85b898.png]]
The current design contemplates three major workflows for the platform as the base functionality:  
1. Ingesting Data  
The CIRP will allow for the ingestion of common file types used in research labs: CSV, XML, JSON, VCF, MS Accesss, DICOM and PNG. Each piece of data is associated with a MRN or a Research ID (RID) depending on the role & permission of the researcher. The researcher can also specify if they want this data to be available to all researchers, a subset of researchers, or just themselves. The first time a new type of data is introduced to CIRP, the data model is defined by the user so that CIRP understands what is contained in the file, and how it relates to other data structures that already exist. Then the file is either dropped into a webpage, or into a pre-defined directory on the network, and CIRP will check the contents of the file, and store the data.

2. Cohort Browsing  
The CIRP has a web portal for cohort browsing, as allowed for by REB approvals. The web application allows the researcher to browse the data using the full data model – a combination of the clinical data plus all of the research data that has been added to CIRP. Using the data model, the researcher can choose the elements they would like to search for (for example: all NSCLC patients who have tested positive for EGFR), and they will be presented with the total number of patients in that cohort. They can preview the data that was found, if they have the permissions (identified or de-identified, REB approval or not).

3. Extract  
Once the researcher has found a cohort of interest, if they have appropriate permissions, they can request an extract of the data. They choose the specific data fields of interest, or ”all available data”. The CIRP will then create a new Virtual Machine (VM) for the researcher that contains a database (Mongo DB) of the cohort. The researchers can then do with that database anything they need – run R Scripts, SAS, or build custom tools. They can also extend the data and contribute the new data base to CIRP, or contribute their custom tools back to CIRP. The VM can be shared intra- and inter-institutionally for research collaborations. It will be a managed environment (hosted)and is backed up and maintained, initially on HPC4

## Backbone
It is currently contemplated to be housed in the HPC4H infrastructure. This platform can support the requirements for The Living Biobank, the clinical data integration for IMPACT/COMPACT & GENIE, and multi-institutional projects with TFRI & OICR. 
