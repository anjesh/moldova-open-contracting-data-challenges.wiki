
### Analysing the contracts data

Use the following [excel data](https://github.com/anjesh/moldova-open-contracting-data-challenges/raw/master/contracts-raw.xls) to find the followings

1. Find the contractor who has been awarded the highest contract value till date as per data.
2. Which agency procured that particular goods/services from the above contractor?
3. What is the total number and value of contracts that the above agency has awarded till date?
4. How many contractors have been awarded by the above agency till date?
5. What % of the total contracts (in terms of value) has been awarded to the top contractor by that agency till date?
6. Find the share of all the contractors for that agency in terms of contract value.
7. Find the top contractors for all the available contract start years for the above agency.
* Now you may carry out the above steps for similar analysis for any given year. 

> NOTE: You may use the portal http://opencontracting.date.gov.md/ to find the answers for the first few questions, but later will have to use excel for more detailed analysis. You will be using various functionalities of excel like sort, filter, formula, pivot table in finding the answers to above questions.

[See Solution](https://github.com/anjesh/moldova-open-contracting-data-challenges/wiki/Analysing-the-Contracts-Data)
### Finding linkages with other datasets

There are other datasets available which could be linked with the contractors' information from "Courts" and "State Register of Legal Entities"

* State Register of Legal Entities: The [Government Portal on Open Data](http://date.gov.md/) has companies information in excel format (see [here](http://date.gov.md/ckan/ro/dataset/11736-date-din-registrul-de-stat-al-unitatilor-de-drept-privind-intreprinderile-inregistrate-in-repu/resource/68770138-0b36-4aaf-aa13-183ed81ded17)). This portal [companii.md](http://companii.md/) has compiled the excel data into searchable format. 

[See Details](https://github.com/anjesh/moldova-open-contracting-data-challenges/wiki/Finding-linkages-with-other-datasets:-Company-Database)

* Portal of National Courts: The [Portal of National courts](http://instante.justice.md/) has links to various courts portal, which contains the court decisions of different legal entities. All these data from all the portals are extracted and presented in searchable form at https://moldova-opencontracting.herokuapp.com/searchcases. 
> You may see the court decisions count of various contractors [here](https://github.com/anjesh/moldova-open-contracting-data-challenges/blob/master/company_court_decisions.csv). Since the following data is generated from the basic text analysis as the court decisions don't contain any information on the company identifiers, you may find some issues with the data if you search for these companies, for example https://moldova-opencontracting.herokuapp.com/searchcases?q=Dita+EstFarm

[See Details](https://github.com/anjesh/moldova-open-contracting-data-challenges/wiki/Finding-linkages-with-other-datasets:-Court-Decisions)