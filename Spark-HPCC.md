# Spark-HPCC Connector for HPCC Systems Platform and Spark Connectivity

This example demonstrates how to use the Spark-HPCC Connector to read and write data from / to HPCC Systems clusters, as well as providing basic setup information for the Spark-HPCC connector.

## Spark-HPCC Connector Installation:

---

The Spark-HPCC Connector jar and its dependencies need to be made available to all Spark worker nodes and the Spark driver application. This can be done by adding the Spark-HPCC connector jar to the classpath on every node in the Spark cluster and to the classpath for the Spark driver, or by using the ```--jars``` option when executing spark-submit or pyspark.

Download the Spark-HPCC jar with dependencies from Maven Central: https://mvnrepository.com/artifact/org.hpccsystems/spark-hpcc

### Example of using the jars option:
```
pyspark --jars spark-hpcc-9.2.2-1-jar-with-dependencies.jar
```

### Adding Spark-HPCC jar to classpath
The Spark-HPCC jar can also be added to the classpath through various means depending on the configuration of your Spark cluster, more information about updating the classpath can be found within the Spark documentation: https://spark.apache.org/docs/latest/configuration.html

# Writing Data to HPCC Systems

---

A Spark Dataframe can be written to HPCC using the Spark DataSource API.
- **Mode**: This is the Spark SaveMode, the Spark-HPCC Connector supports: *[ErrorIfExists, Ignore, Overwrite]*
    - Defaults to ErrorIfExists
- **Host**: The URL of an ESP running on the target HPCC Systems cluster.
- **Username / Password**: Credentials for an HPCC Systems cluster user, can be empty or null if security isn't enabled on the target cluster.
- **Cluster**: The name of the underlying Thor cluster storage plane, this will change based on the target HPCC Systems cluster configuration, but will default to "mythor" on bare-metal and "data" on containerized systems.
- **Path**: The file path for the dataset within the HPCC Systems cluster. **Note** Spark-HPCC versions [9.2.110, 9.4.84, 9.6.36, 9.8.10] and above allows for paths to be defined with "/" path delimiter instead of the HPCC "::" delimiter this fixes URI formatting errors on Databricks.
- **Compression**: The compression algorithm to use when writing the file to the HPCC Systems cluster.
    - Options: *[default, none, lz4, flz, lzw]*

# Reading Data from HPCC Systems

---

A dataset from within an HPCC Systems cluster can be read via the Spark Datasource API.

- **Host**: The URL of an ESP running on the target HPCC Systems cluster.
- **Username / Password**: Credentials for an HPCC Systems cluster user, can be empty or null if security isn't enabled on the target cluster.
- **Cluster**: The name of the underlying Thor cluster storage plane, this will change based on the target HPCC Systems cluster configuration, but will default to "mythor" on bare-metal and "data" on containerized systems.
- **Path**: The file path for the dataset within the HPCC Systems cluster. **Note** Spark-HPCC versions [9.2.110, 9.4.84, 9.6.36, 9.8.10] and above allows for paths to be defined with "/" path delimiter instead of the HPCC "::" delimiter this fixes URI formatting errors on Databricks.
- **limitPerFilePart**: *Optional* Limit on the number of records to be read per file part / partition within the HPCC Systems dataset.
- **recordSamplingRate**: *Optional* The percentage of records to sample from the dataset. Range: [1e-12,1.0]
- **recordSamplingSeed**: *Optional* The seed that controls the random generation used for sampling. The same seed against the same HPCC cluster and HPCC platform version should result in the same sampling.
- **projectList**: *Optional* The columns that should be read from the HPCC Systems dataset.
- **useTLK** *Optional* Defaults to false, determines whether or not the TLK (Top Level Key) should be used when reading index files.
- **fileParts** *Optional* List of file parts to read; supports a comma-separated list of files, file part ranges, or a combination of both.
- **stringProcessing** *Optional* Comma separated list of processing rules to apply to strings available rules: [NONE, TRIM, TRIM_FIXED, EMPTY_TO_NULL]. Default behavior is NONE. TRIM will apply left and right trim all strings, TRIM_FIXED will apply left trim and right trim for only fixed length strings, and EMPTY_TO_NULL will convert empty strings to a null value.\n"

---
## Troubleshooting:
- **Empty dataset**: This typically indicates that an error occured on one or more of the worker nodes during the read process, the worker logs should contain more information about the particular failure.