Big Data Analytics (BDA) Assignment
About
This repository contains practical assignments completed for the Big
Data Analytics (BDA) course. The work covers Big Data storage,
processing, querying, data transformation, and analysis using Hadoop
ecosystem tools, Apache Spark, and MongoDB.
Technologies Used
- Apache Hadoop / HDFS -- Distributed storage and file management.
- Apache Hive -- Data warehousing and SQL-like querying.
- Apache Pig -- Data processing using Pig Latin.
- Apache Spark / PySpark -- Distributed data processing and
  analytics.
- MongoDB -- NoSQL database operations, performed using MongoDB
  Compass.
- Java -- Hadoop MapReduce programs.
- Python -- Data processing and analysis.
- Ubuntu / WSL2 -- Practical execution environment.
Repository Structure
BDA_Assignment/
├── Module1/
│   ├── Experiment1/
│   └── Experiment2/
├── Module2/
│   ├── Experiment3/
│   ├── Experiment4/
│   └── Experiment5/
├── Module3/
│   └── MongoDB practical files (exported from MongoDB Compass)
├── Chapter12/
├── Chapter13/
├── Chapter14/
├── Chapter15/
├── Chapter16/
├── Chapter17/
└── Chapter18/
The Module3 folder is a placeholder until the MongoDB Compass
collections/documents are exported and added to this repository. The
exact Module3 experiment names and files should be updated after
export.

Practical Topics
Hadoop and HDFS
- Creating and managing HDFS directories.
- Uploading, listing, viewing, and deleting files in HDFS.
- Working with distributed data storage.
Hadoop MapReduce
- Processing datasets using Java Mapper and Reducer programs.
- Hashtag counting.
- Telecom call detail record processing with a custom partitioner.
Apache Pig
- Loading, filtering, transforming, and processing datasets using Pig
  Latin.
- Clickstream data processing.
Apache Hive
- Creating tables and querying structured datasets using HiveQL.
- Data warehousing and data analysis.
Apache Spark / PySpark
- Movie review analysis.
- Website page popularity analysis.
- Fraud detection / streaming-related practical files.
- Intelligent search ranking using PageRank and TF-IDF.
MongoDB
- NoSQL database practicals performed using MongoDB Compass.
- Exported collection data and related scripts will be included in
  Module3/ when available.
Software Requirements
- Ubuntu Linux or WSL2
- Java JDK
- Hadoop
- Apache Hive
- Apache Pig
- Apache Spark
- Python 3
- MongoDB Compass
Running Spark Programs
If Spark is installed in ~/spark, configure the environment:
export SPARK_HOME=$HOME/spark
export PATH=$SPARK_HOME/bin:$SPARK_HOME/sbin:$PATH
Run a PySpark program from its folder:
spark-submit --conf spark.log.level=WARN filename.py
Replace filename.py with the required script name.
Common HDFS Commands
List HDFS root directories:
hdfs dfs -ls /
Create a directory:
hdfs dfs -mkdir -p /input
Upload a local file:
hdfs dfs -put filename.txt /input/
View a file:
hdfs dfs -cat /input/filename.txt
MongoDB Compass Export
To include MongoDB practical data in this repository:
1. Open the required database and collection in MongoDB Compass.
2. Select the collection.
3. Choose Export Data.
4. Select JSON or CSV, depending on the practical requirements.
5. Save the exported file inside the corresponding
   Module3/Experiment.../ folder.
6. Add any scripts or query notes used in the practical to the same
   experiment folder.
Do not include database passwords, connection strings containing
credentials, or other private information in the repository.
Learning Outcomes
- Understand Big Data concepts and distributed computing.
- Store and manage data using HDFS.
- Process data using Hadoop MapReduce and Apache Pig.
- Query and manage structured data using Hive.
- Analyse datasets using Apache Spark and PySpark.
- Work with NoSQL databases using MongoDB Compass.
- Gain practical experience with Linux and Big Data tools.
Author
Pavithra

Big Data Analytics -- Practical Assignment
