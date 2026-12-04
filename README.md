# Big Data Analytics (BDA) Assignment

## About the Project

This repository contains practical assignments and experiments completed
as part of the **Big Data Analytics (BDA)** course.

The work focuses on understanding Big Data technologies and implementing
data storage, processing, transformation, and analysis using different
tools.

## Technologies Used

-   **Apache Hadoop** -- Distributed storage and processing of large
    datasets.
-   **HDFS** -- Hadoop Distributed File System.
-   **Apache Hive** -- Data querying and warehouse management using
    HiveQL.
-   **Apache Pig** -- Data processing using Pig Latin.
-   **Apache Spark** -- Distributed data processing.
-   **PySpark** -- Python API for Apache Spark.
-   **Python** -- Programming and data analysis.
-   **Ubuntu / WSL2** -- Execution environment.

## Repository Structure

``` text
BDA_Assignment/
├── Module1/
│   └── Experiment folders
├── Module2/
│   └── Experiment folders
├── Chapter13/
├── Chapter14/
├── Chapter15/
├── Chapter16/
└── Chapter18/
```

*Update this structure to match the folders actually included in your
repository.*

## Practical Topics

-   HDFS file and directory management.
-   Big Data processing concepts using Hadoop.
-   Data transformation using Apache Pig.
-   Data warehousing and queries using Apache Hive.
-   Data analysis using Apache Spark and PySpark.
-   Movie review analysis.
-   Website page popularity analysis.
-   Intelligent search ranking using PageRank and TF-IDF.

## Software Requirements

-   Ubuntu Linux or WSL2
-   Java JDK
-   Hadoop
-   Apache Hive
-   Apache Pig
-   Apache Spark
-   Python 3

## Setup

### 1. Clone the repository

``` bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd BDA_Assignment
```

### 2. Configure Spark (if Spark is installed at `~/spark`)

``` bash
export SPARK_HOME=$HOME/spark
export PATH=$SPARK_HOME/bin:$SPARK_HOME/sbin:$PATH
```

### 3. Run a PySpark program

``` bash
spark-submit --conf spark.log.level=WARN filename.py
```

Replace `filename.py` with the actual script name.

## Common HDFS Commands

List HDFS root directories:

``` bash
hdfs dfs -ls /
```

Create a directory:

``` bash
hdfs dfs -mkdir -p /input
```

Upload a local file to HDFS:

``` bash
hdfs dfs -put filename.txt /input/
```

View an HDFS file:

``` bash
hdfs dfs -cat /input/filename.txt
```

## Learning Outcomes

-   Understand Big Data concepts and distributed computing.
-   Store and manage files using HDFS.
-   Process and transform datasets using Pig and Spark.
-   Query structured data using Hive.
-   Analyse datasets using Big Data tools.
-   Gain practical experience with Linux commands and distributed data
    processing.

## Author

**Pavitra**

Big Data Analytics -- Practical Assignment

------------------------------------------------------------------------

*Created for academic learning and practical implementation of Big Data
technologies.*
