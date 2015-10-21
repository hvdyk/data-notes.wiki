#Sources -Technical Solutions
## Metadata Standards

## Azure Data Catalog
[short video](https://www.youtube.com/watch?t=18&v=GcAbjWOpcNg)

[Microsoft blog post announcement](http://blogs.technet.com/b/machinelearning/archive/2015/07/09/announcing-the-public-preview-of-azure-data-catalog.aspx)

[Intro article](http://www.jamesserra.com/archive/2015/07/microsoft-azure-data-catalog/)

`Available July 13, 2015.
Microsoft Azure Data Catalog, which is an enterprise metadata catalog / portal for the self-service discovery of data sources. A tool to catalog metadata.`

`Businesses of every size face the challenge of sifting through their myriad data sources and discovering the right ones for a given problem. Although businesses collect and store tons of data as part of their everyday activities, too often they fail to reap the full benefit of all the data that’s being gathered. Employees too often end up spending more time searching for data than they actually do working with the data itself.`

`Uses a crowdsourced approach. Any user, can register, enrich, discover, understand and consume data sources. Every user is empowered to register the data sources that they use. Registration extracts the structural metadata from the data source and stores it in the cloud-based Catalog, while the data itself remains in the data source.`

`Crowdsourced annotations let users who are knowledgeable about the data assets registered in the Catalog to enrich the system at any time. This helps others understand the data more readily, including its intended purpose and how it’s being used within the business.`

`Azure Data Catalog also lets users discover data sources by searching and filtering. Users can then connect to data sources using any tool of their choice, and they can similarly work with the data that they need using the tools with which they are already familiar.`

`Azure Data Catalog bridges the gap between IT and the business – it encourages the community of data producers, data consumers and data experts to share their business knowledge while still allowing IT to maintain control and oversight over all the data sources in their constantly evolving systems.`

`There will be open API’s to allow 3rd parties to integrate directly with the Data Catalog for both registration and discovery of data sources.  There will be both a free and standard edition (the free version has limits on the max number of users and max number of catalog objects).`

`The Azure Data Catalog is an evolution of the existing Data Catalog that today ships as a feature of Power BI for Office 365.  Soon the two catalogs will merge into a single service.  The exact timings and details for how the Azure Data Catalog might integrate into the Power BI service and Power BI Designer is still to be decided.`

##[Business Data Catalog in Office SharePoint Server](https://msdn.microsoft.com/en-us/library/office/ms563661(v=office.12).aspx)

`Business Data Catalog is a new business integration feature in Microsoft Office SharePoint Server 2007. It is a shared service and it enables Office SharePoint Server 2007 to surface business data from back-end server applications without any coding. Business Data Catalog bridges the gap between the portal site and your business applications and enables you to bring in key data from various business applications to Office SharePoint Server 2007 lists, Web Parts, search, user profiles, and custom applications.`

`Business Data Catalog provides built-in support for displaying data from databases and Web services. That is, you can use Business Data Catalog to display data from your SAP, Siebel, or other line-of-business (LOB) application via Web services or databases.`

`Business Data Catalog is the key infrastructural component around which the other Business Data features of Office SharePoint Server 2007 are built.`

`One of the major design goals for Business Data Catalog is to enable you to surface business data from various LOB applications such as SAP, Siebel, and databases in Office SharePoint Server 2007 with minimal coding effort. To achieve this goal, Business Data Catalog provides homogeneous access to the underlying data sources with a metadata model that provides a consistent and simplified client object model.`

`Typically, metadata authors with a skill set equivalent to that of a database developer describe the API of business applications by using the metadata model. Administrators register business applications in the Business Data Catalog after which the data in the business application is immediately available to you on your portal site through the other Office SharePoint Server 2007 Business Data features and object model. `


[Overview](https://msdn.microsoft.com/en-us/library/office/ms551230(v=office.12).aspx)

[Metadata Model](https://msdn.microsoft.com/en-us/library/office/ms566019(v=office.12).aspx)

Metadata is data about the business applications' APIs. For each business application, metadata defines the business entities that the business application interacts with and the methods available in the business application. Metadata authors define metadata by using XML. The Business Data Catalog stores the metadata in the metadata repository.

Metadata is data about the business application, not the line-of-business (LOB) data itself. LOB data exists only in the business application.

Metadata Schema

The Business Data Catalog provides a schema definition file (XSD) that defines the schema that is allowed in the XML file, which in turn defines the metadata for a business application. The XML documents must adhere to this schema.

You can find the BdcMetadata.XSD file in the \Bin directory of your Office SharePoint Server 2007 installation, typically at <Root>\Program Files\Microsoft Office Server\12.0\Bin. 

[To add an application definition to the Business Data Catalog](https://msdn.microsoft.com/en-us/library/office/ms500657(v=office.12).aspx)

1. Open SharePoint 3.0 Central Administration. 

2.In the left navigation pane, click the name of your Shared Services Provider (SSP).

3.In the Business Data Catalog section, click Import application definition.
 
4.In the Import Application Definition page that opens, browse to the XML file that contains the metadata for a business application, and then click Import

[Tools]

[MOSS BDC Design Studio](www.simego.com)

[Data Synchronisation Studio + Ouvvi](https://www.simego.com/install/data-synchronisation-studio)

[bdcmetaman] (http://www.lightningtools.com/bdc-meta-man/default.aspx)

[Moss SDK] (http://www.microsoft.com/downloads/details.aspx?FamilyId=6D94E307-67D9-41AC-B2D6-0074D6286FA9&displaylang=en)

##Data Catalog in PowerBI

Publishing Shared Queries in the Data Catalog

As you learned earlier, Power Query is Microsoft's new SSBI tool for extracting and transforming data. Power Query is especially powerful in the cloud because it allows you to shape the data as you are pulling it into the Power BI service. For example, you can write powerful expressions in Power Query to generate calculated columns from existing columns. You can merge columns and append rows from multiple data sources into a single table. If you are working with a table in which you do not like the layout of rows and columns, you can perform a table operation such as transpose, pivot or unpivot.

Once you have created a query with Power Query, you can then published it into a shared repository in Power BI known as the Data Catalog. The Data Catalog fosters collaboration because it allows business users with Power Query skills to share their efforts with less technical users. Microsoft has coined the term Data Steward to describe an individual who uses Power Query to create shared queries for other users. Once a Data Steward has created a set of queries, less-technical business users can discover them in the Data Catalog through search and use them to create dashboards and reports.

One critical aspect of a BI project is validating that the underlying data is reliable and trustworthy. After all, a BI report is only as accurate as the data used to create it. Therefore, a BI project should include some form of governance that is used to validate the data that will be used to create dashboards and reports. To this end, Power BI supports the idea of certifying a shared query that's been added to the Data Catalog. By publishing a certified query, a Data Steward is vouching that it will return data that is trustworthy and reliable. By using certified queries, a company can enforce a governance policy on the underlying data while still embracing the main tenants of SSBI.


