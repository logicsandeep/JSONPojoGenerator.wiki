Welcome to the JSONPojoGenerator wiki!

yum search jdk

sudo yum install java-1.7.0-openjdk java-1.7.0-openjdk-devel
sudo yum install wget
 cd ~
sudo wget http://apache.claz.org/hadoop/common/hadoop-2.6.0/hadoop-2.6.0.tar.gz

 tar xzf hadoop-2.6.0.tar.gz
 mv hadoop-2.6.0 hadoop

sudo vi ~/.bashrc

export HADOOP_HOME=/home/ec2-user/hadoop
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin

source ~/.bashrc

Edit  $HADOOP_HOME/etc/hadoop/hadoop-env.sh
export JAVA_HOME=/usr/lib/jvm/java-1.7.0-openjdk

cd $HADOOP_HOME/etc/hadoop
Edit core-site.xml
<configuration>
<property>
  <name>fs.default.name</name>
    <value>hdfs://localhost:9000</value>
</property>
</configuration>

Edit hdfs-site.xml
<configuration>
<property>
 <name>dfs.replication</name>
 <value>1</value>
</property>
Edit mapred-site.xml
<configuration>
 <property>
  <name>mapreduce.framework.name</name>
   <value>yarn</value>
 </property>
</configuration>

<property>
  <name>dfs.name.dir</name>
    <value>file:///home/ec2-user/hadoop/hadoopdata/hdfs/namenode</value>
</property>

<property>
  <name>dfs.data.dir</name>
    <value>file:///home/ec2-user/hadoop/hadoopdata/hdfs/datanode</value>
</property>
</configuration>

Edit yarn-site.xml
<configuration>
 <property>
  <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
 </property>
</configuration>

hdfs namenode -format

 cd $HADOOP_HOME/sbin/
start-dfs.sh
 start-yarn.sh

## HBASE site.xml


	<property>
           <name>hbase.rootdir</name>
           <value>hdfs://localhost:9000/hbase</value>
       </property>
       <property>
   <name>hbase.cluster.distributed</name>
          <value>true</value>
       </property>
       <property>
           <name>hbase.zookeeper.quorum</name>
           <value>localhost</value>
       </property>
      <property>
           <name>dfs.replication</name>
           <value>1</value>
      </property>
      <property>
           <name>hbase.zookeeper.property.clientPort</name>
           <value>2181</value>
      </property>
      <property>
           <name>hbase.zookeeper.property.dataDir</name>
           <value>/home/ec2-user/hbase/zookeeper</value>
       </property>




Important links:

[Hadoop Installation](http://tecadmin.net/setup-hadoop-2-4-single-node-cluster-on-linux/)
[Hadoop with Hbase](http://www.tutorialspoint.com/hbase/hbase_installation.htm)
[HBASE Thrift API ](https://github.com/ddraj/hbase-trunk-mttr)