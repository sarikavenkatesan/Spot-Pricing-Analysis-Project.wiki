•	The project is about analyzing the spot pricing data, which was freely available from the Kaggle website 

•	The downloaded dataset size is around 2GB.

•	Configured S3 bucket policies to make my data private and secured.

•	The data was downloaded to AWS reliable storage service Simple Storage Service (S3) bucket.

•	The data was compressed using different compression techniques and took the benchmarks for compressing the data.

•	Bzip2 compression technique was used to upload the data to S3.

•	Launched an ad-hoc EMR (5.7.0) cluster with 5 m3.2xlarge core/task nodes with all the applications like Hive, Spark, Pig, Ganglia, Zeppelin.

•	This process was developed and analyzed using tools like Hive using Hue and Spark using Zeppelin notebook. The same was later tested on AWS Athena.

•	Took the benchmarks on the execution times while running using Spark (Python), Hive, and Athena.

•	Used Ganglia to monitor the cluster resources usage like CPU and memory across each node when the application is running.

•	Also, monitored the YARN cluster resources usage on the web UI including Application Master UI in both Tez and Spark.
