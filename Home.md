{
"argv": [
        "/home/USER/ENV_NAME/bin/python3",
        "-m",
        "ipykernel_launcher",
        "-f",
        "{connection_file}"
      ],
      "display_name": "my_env + Pyspark(Spark 2.2.0) 128g - Custom kernel",
      "language": "python",
      "env": {
        "ARROW_LIBHDFS_DIR": "/opt/cloudera/parcels/CDH/lib64",
        "LD_LIBRARY_PATH": "/opt/cloudera/parcels/CDH/lib64:/usr/local/cuda/lib64:/usr/local/cuda
/nvvm/lib64:/usr/local/lib:/usr/lib/oracle/12.2/client64/lib",
        "PYSPARK_PYTHON": "/opt/anaconda/bin/python",
        "SPARK_HOME": "/opt/cloudera/parcels/SPARK2/lib/spark2",
        "HADOOP_CONF_DIR": "/etc/spark2/conf/yarn-conf",
        "HADOOP_CLIENT_OPTS": "-Xmx2147483648 -XX:MaxPermSize=512M -Djava.net.preferIPv4Stack=true",
        "PYTHONPATH": "/opt/cloudera/parcels/SPARK2/lib/spark2/python/lib/py4j-0.10.4-src.zip:/opt
/cloudera/parcels/SPARK2/lib/spark2/python/",
        "PYTHONSTARTUP": "/opt/cloudera/parcels/SPARK2/lib/spark2/python/pyspark/shell.py",
        "PYSPARK_SUBMIT_ARGS": " --master yarn --deploy-mode client --driver-memory 128g --executor-
memory 16g --conf spark.dynamicAllocation.maxExecutors=10 --executor-cores 3 pyspark-shell"
 }
}