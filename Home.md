Welcome to the spark-rest-service wiki!

Data Engine platform is evolving in recent times and more business interactive platforms are coming up in the market. Customers want to run ad-hoc queries or spark jobs to pull reports from the data warehouse platform. The more interactive way of building ad-hoc job execution platform should supports submitting jobs through REST service and get the status of the jobs as well.

Livy service provides the capability of submitting Spark Jobs through REST API.

This project demonstrate how to submit the Spark Jobs through REST call.

1.Built the spark-analytics spark projects and create the assembly.

2. Assembly jar is saved into HDFS 
   /user/hadoop/parking/stream-analytics.jar

3. Run the application with following parameters

  **scala -e 'JobSubmitService' className jarHDFSPath [extraargs]**

For example the main class of stream-analytics application is com.ravi.spark.analytics.SparkLivyTest

_scala -e 'JobSubmitService' com.ravi.spark.analytics.SparkLivyTest /user/hadoop/parking/stream-analytics.jar _
