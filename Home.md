- [Why do we need it?](#why-do-we-need-it-)
![](https://github.com/MichaelMuell/flexible_data_warehouse/blob/main/images/Untitled%20picture.png)


# Why do we need it? 

[Article published in Towards Data Science](https://towardsdatascience.com/how-to-really-improve-your-business-processes-with-dashboards-737941090228)

The dashboard that shows just numbers misses the point.

The first thought that comes to mind when thinking about Self Service BI is a beautiful dashboard that shows the critical business numbers while giving you an excellent overview of everything you need to know and how those numbers perform over a given time frame.

How could this not be helpful?

Well, let’s think about what the average middle manager that will use the tool later needs.

You might ask why only middle managers would use these tools. The simple answer is that if you had to prepare a C-level dashboard, it would be too big to consume.

It’s the Controller’s job to take and prepare presentations that point out the critical numbers on a given moment and prepare presentations that highlight their specific relevance. Designing an automated Dashboard fails as the story that the data needs to tell can vary significantly in a given circumstance.

In contrast, it seems useful that a Controller uses BI tools to make sense of the data before preparing a C-level presentation. With augmented analytics, a machine might do this prioritization of abnormal data in the future. However, the future is not now. At least not in your average industrial company.

Actually, the topic is quite big and deserves a separate post. For this article’s sake, let’s agree that the middle manager is the main target for Self Service BI tools.

The main job of the middle manager is process optimization.

Process optimization is a multi-step process. Depending on your source, the number of steps and their names might vary. Generally speaking, it’s the following:

Identify that there is a problem

Analyze the root-cause

Define actions and execute them

Check if the actions were successful

image 1–1 by the author

The managers’ success is measured mainly by this task. That is correct in most cases as he is usually receiving a bonus based on how well the KPIs under his responsibility perform over a given period. Our goal is to design an information system to support him with this task. The best way to do that is to help him answer the main questions related to each step based on the data we have:

Is there a problem?

What caused the problem?

Which actions should we take?

Were the actions successful?

From looking at the questions above, you can already tell that the dashboard described at the beginning of this article only helps answer the first question. Most of the value that an automated analytics solution could have is left out.

Let’s have a look at how a more sophisticated solution could answer these questions. I took the screenshots from one of the actual dashboards we implemented at my company. To make it readable at this page layout, I included only the essential parts (lego bricks) of each dashboard part to get the point across. The numbers are anonymized.

IDENTIFY / Is There a Problem?

image 2–1 by the author

In this screenshot, you can see the classic dashboard that usually gets printed on marketing materials. The actual numbers of last period’s KPI were placed on top. Below you can see the trend over the previous months. If the KPI crosses a certain threshold, it turns green/red to indicate whether the result got better or worse than last month. For each KPI, you can jump to the root cause analysis by double-clicking.

ANALYZE / What Caused the Problem?

The main idea is that a bad result is, in most cases, not caused by the average. Most of the time, outliers drag down the overall result. Consequently, showing a top-level KPI without quickly allowing for root cause analysis leads to ineffective actions as the vast majority of dimension members is not a problem. Problems often cluster around a particular attribute of a dimension that all members have in common.

For example, Suppliers based in Hong Kong perform worse than suppliers from other countries. It’s easy to then drill down into suppliers from Hong Kong.

image 3–1 by the author

By spreading out the KPI along critical dimensions and attributes, the manager can quickly narrow down the possible causes.

ACT / Which Actions Should We Take?

As the time available to the team for making improvements is limited, it’s essential to prioritize effective actions. To find the most effective actions, we need to first think about which actions the manager can take and which dimensions will be influenced. Most of the time, it turns out to be not that many, so it’s even more important to know them. Examples might be his direct reports, specific system settings, and vendors or customers.

In the analysis section, we already discussed the importance of outliers. Outliers are exponentially more beneficial to work on as the same action is usually required to improve both an outlier and an average member, while the potential increase of the overall KPI is much greater with the outlier.

image 4–1 by the author

The graph above shows the top customers that had the worst impact on the KPI over the last period. Most of the time, we can calculate this by the overall KPI of the customer times the transaction/activity frequency. E.g., A frequent customer performing bad will drag down the overall KPI more than a one time customer.

When we compare this potential for improvement for each customer, we can see that customer 352581 has much more potential than customer 272873. Assuming the same amount of work is required to improve each customer, it’s a much better choice to work on customer 352581.

This shows that the impact we can have with our actions is more determined by which customers we chose in the first place than how well we carry out the activities.

Assuming we have time to work on the top 3 customers each month, we can now simulate the overall KPI outcome. You can see the second green bar on the leading three suppliers in image 4–1. Improving these customers with 90% confidence would result in below improvement on the overall KPI.

image 4–2 by the author

image 4–3 by the author

Confidentiality and customer choice can be adjusted without additional effort, which allows the manager to simulate possible actions, formulate the best measures, and set a realistic target for the next period.

Including the managers’ expert business knowledge in this step is essential as specific customers will have more or less business in the future, or some customers might be harder to handle than others.

CHECK / Were the actions successful?

image 4–4 by the author

Setting a goal to achieve for each period helps the manager understand if the defined actions were successful. It’s a step often overlooked but extremely important because it shows the improvement over time and, therefore, the team’s work.

In a real-world scenario, the chart never increases steadily but looks more like the stock market’s ups and downs. As with the stock market, if the trend goes up, the actions are successful. If decreases can be explained (e.g., CoVid19), everything is fine.

image 5–1 by the author

The chart shows the target SET for each month compared to the actual figures.

image 6–1 by the author

You can think of the improvement process as a circle that continually iterates, moving upwards in the best case.

Similarly, the dashboard's value can be judged by the value difference between the introduction and the current period over time.

However, it’s essential to understand that the actions taken and not the dashboard itself are responsible for the improvement.

How does it work ? 

How is it working exactly? 

Systems:

 

Data Factory:

 

D-System: https://adf.azure.com/en-us/authoring/dataflow/O2C_INGEST_ACCOUNTS_RECEIVEABLES?factory=%2Fsubscriptions%2F770faa00-73c9-4505-be0e-9fd399518c7f%2FresourceGroups%2Fsdp-s-fssc%2Fproviders%2FMicrosoft.DataFactory%2Ffactories%2Fsdp-s-d-fssc-df

P-System:

https://adf.azure.com/en-us/authoring?factory=%2Fsubscriptions%2F11737385-67b3-4577-8eb6-d5e4551e47e3%2FresourceGroups%2Fsdp-s-fssc%2Fproviders%2FMicrosoft.DataFactory%2Ffactories%2Fsdp-s-p-fssc-df

SQL Server:

 

D-System:

sdp-s-d-sqls.database.windows.net

P-System:

sdp-s-p-sqls.database.windows.net

SAC Fileserver:

 

Input External Excel files

\\schaeffler.com\herzogenaurach\DATA\SZ-HZA-Z\Projects\BW_SAC_Upload\FI\FSSC_IMPROVEMENT_FRAMEWORK\INPUT

 

Export Models

\\schaeffler.com\herzogenaurach\DATA\SZ-HZA-Z\Projects\BW_SAC_Upload\FI\FSSC_IMPROVEMENT_FRAMEWORK\OUTPUT

 

Additional Files by Business:

\\schaeffler.com\herzogenaurach\DATA\SZ-HZA-Z\Projects\BW_SAC_Upload\FI\FSSC_IMPROVEMENT_FRAMEWORK\Excel Upload 

SAC:

 

https://schaeffler-technologies.eu10.sapanalytics.cloud/sap/fpa/ui/app.html#;view_id=home

Overall Data Flow

Data Source

 

SAP R3 Tables

 

ZSI_IR_IC_OCRLOG

EKKO

EKBE

EBAN

T001

VF_KRED

ADRC

T024

T001S

BSAK

BKPF

BSIK

REGUP

BSID

BSAD

FDM_DCPROC

UDMCASEATTR00

SCMG_T_CASE_ATTR

LIKP

VBUK

KNA1

KNB1

T052

KNKK

 

External Excel Files

INX_OVERDUE_REASON

INX_PAYMENT_CALENDAR

INX_TRADESHIFT_INVOICES

INX_SAMPLE_ORDERS

BW Reports

FI5000 - Vendor incoming invoices

Fi1000 - DSO

EFLOW

v-dp-proc-048-dnno

v-dp-tasks

Data Factory

 

Datasets

 

Source:

DS_BW_FI5000

Input for BW Report FI 5000

DS_BW_FI1000

Input for BW Report FI 1000

DS_EXCEL

Input for Additional Excel files

DS_SDPHUB_EFLOW

Input for EFLOW data

DS_SDPHUB_SAPR3

Input All SAP Tables

DS_SDPHUB_SAPR3

Input All SAP Tables RAW - currently not used

 

Transformation:

 

DS_P2P_SQL_SERVER

All Tables on SQL Server WAVEI

DS_O2C_SQL_Server

All Tables on SQL Server WAVEII

 

Output:

 

DS_CSV

 Output all Files as CSV (Output as Excel not supported)

 

Dataflows

 

 

P2P_INGEST_DATA_ACCOUNTS_PAYABLES --> Transformation + Ingest of Accounts Payables data to SQL Server

P2P_INGEST_DATA_PAYMENTS --> Transformation + Ingest of Payments data to SQL Server

P2P_INGEST_DATA_GENERAL --> Transformation + Ingest of all general data/master Data to SQL Server

 

 

O2C_INGEST_ACCOUNTS_RECEIVEABLES

O2C_INGEST_DATA_EFLOW

O2C_INGEST_DATA_GENERAL

 

 

Note: In general all of these flows could be combined into one for each o2c and p2p. However it's easier for debugging and in the future the parts might have to run separately due to different business requirements by each department.

 

P2P_INGEST_DATA_ACCOUNTS_PAYABLES:

 

Import data from Datasource for a specific table.  

 

Select data

Select relevant columns from table and rename them into names that make sense

 

Filter Data

Filter on chinese company codes

 

KEY!!: Only include data in from the tables that are included in the facts tables from BW report FI5000. Otherwise the table size would be to big for the SQL Server to handle.

 

Add Dowload date to double check when data was last downloaded

 

Insert remaining rows into target SQL : server

 

Use recreate table to delete and recreate the target tables with each load. Avoid duplicates.

 

Same Procedure for all tables in the flow.

 

 

P2P_INGEST_DATA_PAYMENTS

 

Same as above. Check data flow in Data Factory for details

Key Point for table BKPF: Only include rows that are contained in either BSIK or BSAK result set. Otherwise too many lines.

 

 

P2P_INGEST_DATA_GENERAL

Same as above.

 

O2C_FLOWS

Follow the same general structure. Check the Data Factory for details

 

 

Pipelines

 

PIP_TEST

Dummy used for tests. Not used in weekly run.

PIP_O2C_INGEST

Ingest all O2C data to SQL Server

PIP_O2C_TRANSFORM

Execute all O2C Transformation in SQL Server

PIP_O2C_OUTPUT

Output all O2C data onto SAC Fileserver

PIP_O2C_OUTPUT_SCHEMA

Prints first 500 rows of each O2C model to SAC server.

Used to speed up model updates in SAC. Not used in weekly run

PIP_P2P_INGEST

Ingest all P2P data to SQL Server

PIP_P2P_TRANSFORM

Execute all P2P Transformation in SQL Server

PIP_P2P_OUTPUT

Output all P2P data onto SAC Fileserver

PIP_P2P_OUTPUT_SCHEMA

Prints first 500 rows of each P2P model to SAC server.

Used to speed up model updates in SAC. Not used in weekly run

 

PIP_INGEST:

 

 

 

Query SQL statement against BW report with Denodo

 

This kind of irregular step is necessary to make the FI5000 ready as a basis for the INGEST_DATA_ACCOUNTS_PAYABLES Dataflow

 

 

SQL Server

 

Transformation stages 

 

KEY REQUIREMENTS FOR TRANSFORMATION STAGE:

The pipeline has to be procedural on each step in the data factory. If one step fails the pipeline must be able to only rerun from the failed activity

--> Oil in a Pipeline also does not flow back ;-)

 

Rule to ensure that:

Each Stored procedure is only allowed to work with tables of the same name stage or lower:

E.g. Stored procedure CLN can only work with tables CLN and ING

TP1 only with CLN/ING/TP1 etc.

 

TABLES

INGESTED from Data Factory  (Table Names ING_* --> SAP&BW / INX_* --> Excel)

Copy stage from datalake

Never change this tables as otherwise the pipeline has to be rerun completely.

CLEANED  with ETL functions (Table Names CLN_*)

Apply all the ETL functions and data cleaning

TRANSFORM1 Join Data together (Table Names TP1_*)

Join the basic Dimension and tables together

TRANSFORM2 Join Data together (Table Names TP2_*)

Join the Dimensions and Facts tables together

TRANSFORM3 Join Data together (Table Names TP3_*)

Apply Business logic and calculate additional columns

STAGE data for Export to Fileserver (Table Names STA_*)

Create different views that can be consumed via Analytics tools.

 

STORED PROCEDURES

 

The stored procedures are ultimately executed from the data factory Pipeline PIP_TRANSFORMATION.

Each step triggers an EXEC stored procedure that triggers all other stored procedures for that step. E.g.

 

The Procedure P_CLN_EXEC triggers all procedures named *CLN*  etc.

 

 

 

Data Flow

 

 

 

 

 

 

ETL Functions:

 

ETL Functions are not table specific and should be flexible and reusable. They should be controlled with a config file if possible:

 

\\schaeffler.com\herzogenaurach\DATA\SZ-HZA-Z\Projects\BW_SAC_Upload\FI\FSSC_IMPROVEMENT_FRAMEWORK\INPUT\CONFIG.XLSX

 

 

 

This file is updated into table CONFIG with every weekly load. And contains the parameters for each function

 

Name of the function

Relevant table name

Relevant column name

Parameter to be specified for function

Active / Inactive

Specify database schema

 

The config table can then be used whenever needed:

e.g. o2c.p_cln_clean_columns:

exec o2c.p_execute_etl_function @imp_function = 'remove_zero', @imp_tablename = 'sta_irb_full', @schema = 'dbo'

ALTER procedure [o2c].[p_cln_clean_columns] @schema varchar(max) as

declare @table table
(
tablename varchar(50), 
columnname varchar(50),
id int identity(1,1)
)

insert into @table(tablename,columnname)
select table_name, column_name from config 
where FUNCTION_NAME = 'CLEAN_COLUMNS' 
and DB_SCHEMA = @schema

declare @max int
declare @sql varchar(max) 
declare @tablename varchar(50)
declare @columnname varchar(50) 
declare @id int = 1

select @max = max(id) from @table

while (@id <= @max)
begin

select @tablename = tablename, @columnname =columnname from @table where id = @id

set @sql =  'update '+@schema+'.'+@tablename+' set '+@columnname+' = replace('+@columnname+','','','''');
			 update '+@schema+'.'+@tablename+' set '+@columnname+' = replace('+@columnname+',''"'','''');	'

exec(@sql)

set @id = @id +1
end

 

Procedure o2c.p_execute_etl_function:

EXEC o2c.P_EXECUTE_ETL_FUNCTION @Imp_Function = 'REMOVE_ZERO', @Imp_TableName = 'STA_IRB_FULL', @schema = 'dbo'

 

 

Scalar Functions

 

 

 

There are additional Scalar functions that calculate some business logic that's not possible to calculate in SAC.

Sometimes a column is calculated dynamically in SAP and is therefore not saved in a table. These columns must be recalculated.

 

e.g. o2c.fc_calculate_days1

 

 

 

 

SAC

 

The CSV files are imported on a weekly schedule  from:

\\schaeffler.com\herzogenaurach\DATA\SZ-HZA-Z\Projects\BW_SAC_Upload\FI\FSSC_IMPROVEMENT_FRAMEWORK\OUTPUT

 

 

 The scheduling can be setup on the data management tab of the model

 

Current model names mapping:

 

STA_ALL_ITEMS

Payments_All_Items

STA_IRB_FULL

PoC_Invoices_IRB

STA_IRB_FULL_Weekly_Report

STA_IRB_MONTHLY

Invoices_IRB_Snap

STA_OPEN_ITEMS_MONTHLY

Payments_Open_Items

