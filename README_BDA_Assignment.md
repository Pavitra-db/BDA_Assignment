# Big Data Analytics (BDA) -- Practical Assignments

A collection of Big Data Analytics practical activities completed as
part of academic coursework. The repository is organized module-wise to
make experiments, source files, and input data easy to locate.

## Repository Structure

``` text
BDA_Assignment/
├── Module1/
├── Module2/
├── Module3/
├── module 4/
│   ├── Chapter12/
│   ├── Chapter13/
│   ├── Chapter14/
│   └── Chapter15/
└── module 5/
    ├── Chapter16/
    ├── Chapter17/
    └── Chapter18/
```

Folder and chapter names are kept as they appear in the repository.

## Modules and Activities

### Module 1

Contains practical activities and supporting files for Module 1.

### Module 2

Contains practical activities, Java MapReduce source files, input
datasets, and supporting files. The repository includes a telecom Call
Detail Record (CDR) processing activity with files such as:

-   `DropCallDriver.java`
-   `DropMapper.java`
-   `DropReducer.java`
-   `TowerPartitioner.java`
-   `cdr_20261001.log`

Compiled `.class` files and a JAR file are also included where
applicable.

### Module 3 -- MongoDB Activities

Contains MongoDB activity scripts organized by database:

-   `AssetManagementDB`
-   `IoTDB`
-   `college_db`
-   `ecommerceDB`
-   `libraryDB`

The `activity.js` files contain MongoDB commands/examples for the
corresponding activities. Check database names, collection names, and
required data against your lab instructions before running them.

### Module 4 -- Pig, Hive and Spark Activities

Contains chapter-wise practical files:

  -----------------------------------------------------------------------
  Chapter                             Activity / Files
  ----------------------------------- -----------------------------------
  Chapter 12                          Pig sales processing (`sales.csv`,
                                      `sales.pig`)

  Chapter 13                          Clickstream processing
                                      (`access.log`, `clickstream.pig`)

  Chapter 14                          Retail data (`retail.csv`)

  Chapter 15                          Movie review analysis
                                      (`movie_reviews.py`)
  -----------------------------------------------------------------------

### Module 5 -- Spark and Streaming Activities

Contains chapter-wise practical files:

  -----------------------------------------------------------------------
  Chapter                             Activity / Files
  ----------------------------------- -----------------------------------
  Chapter 16                          Website page popularity analysis
                                      (`page_popularity.py`)

  Chapter 17                          Fraud detection and streaming files
                                      (`fraud_logic.py`,
                                      `fraud_local_test.py`,
                                      `fraud_stream_kafka.py`)

  Chapter 18                          Intelligent search / PageRank
                                      (`pagerank_search.py`)
  -----------------------------------------------------------------------

## Technologies and Tools

The repository contains practical work related to:

-   **Hadoop and HDFS** -- distributed storage and Hadoop ecosystem
    activities
-   **Java MapReduce** -- mapper, reducer, driver, and partitioner
    programs
-   **Apache Pig** -- data processing scripts
-   **Apache Hive** -- data warehousing and query activities
-   **MongoDB** -- database activities and JavaScript scripts
-   **Apache Spark / PySpark** -- data processing and analysis
-   **Python** -- analysis and processing programs
-   **Apache Kafka** -- streaming-related activity files

Exact software and version requirements may differ by activity.

## How to Use This Repository

1.  Clone the repository:

    ``` bash
    git clone https://github.com/Pavitra-db/BDA_Assignment.git
    ```

2.  Open the repository folder:

    ``` bash
    cd BDA_Assignment
    ```

3.  Open the required module and activity folder.

4.  Read the source file and comments before running the activity.

5.  Keep input files in the paths expected by the program. Update paths
    only when needed.

6.  Run the activity using the software and version required by your lab
    environment.

## General Execution Notes

-   **Java MapReduce:** Compile the Java source files with the Hadoop
    libraries available in your environment, package them if required,
    and run the driver using the appropriate Hadoop command.
-   **Pig:** Run the `.pig` script using your configured Pig
    installation.
-   **Hive:** Start and configure Hive as required by your setup, then
    execute the activity's Hive statements.
-   **MongoDB:** Connect to the required MongoDB deployment using
    MongoDB Compass or `mongosh`. Verify the script before executing it.
-   **Spark:** Submit Spark Python programs using `spark-submit`. Ensure
    required Python packages and input files are available.
-   **Kafka streaming:** Start the required Kafka services and configure
    brokers and topics before running streaming programs.

Commands and configuration can differ between Windows, Linux, WSL, and
cluster environments. Follow the instructions provided for each lab
activity.

## Important Notes

-   Input files are included only where present in the repository.
-   Some activities may require services, datasets, or configuration
    that are not stored in this repository.
-   Check file paths, database names, collection names, topics, and
    ports before execution.
-   Edit the `.java` and `.py` source files rather than compiled
    `.class` files.
-   Refer to the official lab manual for each experiment's exact
    objective and expected output.

## Author

**Pavitra Devendrachar Badiger**

## GitHub Repository

<https://github.com/Pavitra-db/BDA_Assignment>
