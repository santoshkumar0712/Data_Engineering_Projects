# Data_Engineering_Projects
Data Engineering Projects

Spar Nord Bank has also built a dimensional model datastore (ATM Data Mart) on this ATM transaction data to understand the ATM usage pattern. This exact schema(target schema) of this Data Mart will be provided to you for the sake of this project. Basically, this will be the schema according to which you will be creating tables in Redshift.

Broadly you will be performing the following task-
Extracting the transactional data from a given MySQL RDS server to HDFS(EC2) instance using Sqoop.
Transforming the transactional data according to the given target schema using PySpark. 
This transformed data is to be loaded to an S3 bucket.
Creating the Redshift tables according to the given schema.
Loading the data from Amazon S3 to Redshift tables.
Performing the analysis queries.