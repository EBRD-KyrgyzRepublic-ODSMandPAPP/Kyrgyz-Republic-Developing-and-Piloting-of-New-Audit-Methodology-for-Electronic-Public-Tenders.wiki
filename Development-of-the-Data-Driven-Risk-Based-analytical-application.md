Another EBRD public procurement technical cooperation project implemented a solution which **extracts data from the existing eProcurement system in the Kyrgyz Republic and converts it to the [OCDS](https://standard.open-contracting.org/latest/en/)** while allowing the legacy solution to continue running unaffected. Once the data has been converted to the [OCDS](https://standard.open-contracting.org/latest/en/) it is consolidated in one database.

**The analytical tool for auditors** has been designed to **access this OCDS database directly through an Application Programming Interface (API)**. The modules allow users to analyse the eProcurement data for audit purposes in accordance with the methodology and the auditors can analyse the data, using the dedicated UI, by many different combinations of risk. The comparative analysis of public tenders and contracting authorities is available by risk and by their performance. The semi-automated audit checklist, which analyses eProcurement transactions and risk information to support audit execution, has been developed. The overall result is that auditors have direct access to eProcurement transaction information assessed by automated indicators for potential irregularities and risks and can use it throughout the whole audit cycle. 

<ins>***Development of the Data-Driven Risk-Based analytical application***</ins>

The analytical tool for auditors has been developed using the following fundamental principles:  
- **Modularity:** decomposition into functional modules with the possibility of subsequent parallel development, implementation and maintenance of individual components;
- **Openness:** the use of open data, standards (OCDS) and open source principles;
- **Secure access:** the solution ensures the separation of user rights to access functions and data;
- **Interoperability:** the interface is completely understood, to work with other tools or systems in present or in the future and exchange information with one another based on application  program interfaces (APIs).

The developed architecture of the new analytical tool for auditors is described below and visually represented in Figure 1.

_Figure 1 Data analytics application architecture_

![](https://github.com/DPAteam/Kyrgyz-Republic-Developing-and-Piloting-of-New-Audit-Methodology-for-Electronic-Public-Tenders/blob/master/Figures/Data%20analytics%20application%20architecture.png)

**Suggested infrastructure components which were not covered by the project, however, recommended as next steps in the tool’s development*

**Input data**

* **eProcurement system (ePS)**

The public procurement reform in the Kyrgyz Republic has been ongoing for several years, legislative changes were made and an [electronic public procurement portal](www.zakupki.gov.kg) was created. The Kyrgyz Republic is on the track of becoming yet another country to adopt e-procurement fully. The ePS is still developing and needs to overcome a lot of challenges. However,  the Government of the Kyrgyz Republic is actively introducing IT technologies into all business processes in the state administration, and electronic public procurement is one of the essential directions in the field of digital transformation.

* **OCDS export tool and OCDS database**

A module that integrates with the Kyrgyz Republic eProcurement system Central Database through a dedicated [API](https://github.com/EBRD-KyrgyzRepublic-ODSMandPAPP/Kyrgyz-Republic-Developing-and-Piloting-of-New-Audit-Methodology-for-Electronic-Public-Tenders/blob/master/Figures/Data%20analytics%20application%20architecture.png) structure and stores standardised, cleaned and structured [OCDS](https://standard.open-contracting.org/latest/en/) data in a centralised database. 

**Analytical Application**

* **The automated risk calculation module**

The module performs automatic identification of risks using algorithms for analysing historical data of eProcurement transactions. It models a set of data scenarios and relationships between them, named as a normal and risky scenario. This module can quickly process a significant volume of event data and provide low-latency queries on top of the data. It analyses real-time procurement data by querying this data from the sources in line with coded algorithms and methodology. Queries results are stored inside the module together with each procedure and indicator calculations history. The module calculates each transaction risk level rank and expected value rank. The prioritisation module subsequently uses this information.

* **Prioritisation module**

This module retrieves the results of eProcurement transactions’ risk indicator calculations from the risks calculation engine and other required data from the [OCDS](https://standard.open-contracting.org/latest/en/) relational database. It performs risky transactions queueing as described by the methodology. This module allows users to change prioritisation settings and quickly get new results. The resulted analytical data is displayed via a web UI for the analysis and further processing.
 
* **Checklists module**

This module allows auditors to create and tailor a checklist for contracting authorities and their transactions audit and supports the proper documenting and storage of the information collected during the audit.

**User interface**

The web UI is designed for auditors working with the results of the calculation of automatic risk indicators and with checklists. This web page consists of various information indicators, charts and tabular data that use the results of the calculation of automatic risk indicators and transactional public procurement data as data sources. It includes filtering tools to drill down on the displayed data in accordance with the requirements of the end-user. Also, part of the interface allows managing the checklists during the audit activities through the auditor’s workspace developed as a part of the web UI.