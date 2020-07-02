## Inspire Standard
 
[Inspire](https://inspire.ec.europa.eu/Technical-Guidelines2/Metadata/6541) is an ISO to catalogue geographical file metadata. An example is available [here](https://inspire.ec.europa.eu/id/document/tg/metadata-iso19139/2.0/examples).

Following this ISO, we would like to provide the user the following metadata:


| Information | Description | Notes |
|:-:|:-:|:-:|
| File identifier  | An ID for each RINEX file uploaded | To understand how to set it |
| Metadata language | The language used in the RINEX file | We have to use the [code](https://www.loc.gov/standards/iso639-2/php/code_list.php) related to language encoding *iso639-2*|
| Point of contact | The main information about the user that uploaded the observation | Organization, E-mail, Role, ... |
| Date of the recording | Date referred to the beginning of the recording | Timestamp and timezone |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |



* Metadata date, e.g. timestamp and, optionally, timezone
* Identification Info
* Resource Title, e.g. "Land Use map of MyCountry" in metadata language
* Resource Abstract, non-empty brief narrative summary of the content of the resource
* Responsible organisation and point of contact for the described resource, service maintainer organization, email and role (with [code](http://standards.iso.org/iso/19139/resources/gmxCodelists.xml#CI_RoleCode) related to role encoding *iso19139*)
* Temporal references that include the date of publication, date of last revision, date of creation (with [code](http://standards.iso.org/iso/19139/resources/gmxCodelists.xml#CI_DateTypeCode) related to date encoding ’*iso19139*)
* Keywords for the resource
* Geographic bounding box enabling to the search area of interest/location 

* Validation from expert user -> a box that contains an information whether an expert user of the web service approved the quality of the observation. This box contains also information about the expert user and when he validated the observation. 

