Avro Data Model POC (Adding and Removal of Columns) (An Idea on removing CD)

Step 1 
	Case 1:
Create AVRO data file by using avro-tools-1.7.4.jar 
 
Case 2: 
Create AVRO schema file from the AVRO data file by using avro-tools-1.7.4.jar 
 
Step 2:
Load the AVRO schema file in some location in HDFS 
 
Step 3:
Load the AVRO data to some location in HDFS
 
Step 4:
Create aexternal table in HIVE that points the above to location for data and schema in HDFS location 
create external table testav1
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.avro.AvroSerDe'
STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.avro.AvroContainerOutputFormat'
LOCATION 'hdfs://STANCDEV1TDH/dev/edm/hadoop/ebbs/hdata/test_av/'
tblproperties ('avro.schema.url'='hdfs://STANCDEV1TDH:8020/user/devebbsapp/student.avsc');
 
Step 5:
Check with select and describe query for checking the data and schema
 
 
Step 6:
Now alter the schema file (NOT THE TABLE) for example add column 
ALTER TABLE testav1 SET TBLPROPERTIES (
'avro.schema.literal'='{
  "type" : "record",
  "name" : "student_marks",
  "namespace" : "com.gowtham.avro",
  "fields" : [ {
  "name" : "student_id",
  "type" : "int"
  }, {
  "name" : "subject_id",
  "type" : "int"
  }, {
  "name" : "marks",
  "type" : "int"
  } ,{
  "name" : "add_new",
  "type" : "int"
  } ]
}');
 
Step 6:
Now check the hive table with describe command
 

Step 7:
Delete column: Alter the schema file remove a column then check with describe (Data also got removed)
 

Case 1: Column delete and Insert
Before Delete 2 columns
 
 
After Delete 2 columns 
 
Schema
ALTER TABLE testav2 SET TBLPROPERTIES (
'avro.schema.literal'='{
  "type" : "record",
  "name" : "student_marks",
  "namespace" : "com.gowtham.avro",
  "fields" : [ {
  "name" : "student_id",
  "type" : "int"
  }, {
  "name" : "subject_id",
  "type" : "int"
  }, {
  "name" : "marks",
  "type" : "int"
  } ,{
  "name" : "add_new",
  "type" : ["null","int"],
 "default": null
  } , {
  "name" : "add_new2",
  "type" : ["null","int"],
 "default": null
  } ,
   {
  "name" : "intadd",
  "type" : ["null","int"],
 "default": null
  } ,
   {
  "name" : "intadd2",
  "type" : ["null","int"],
 "default": null
  }]
}');
 
Case 2: Add 2 column
 
Scheme
ALTER TABLE testav1 SET TBLPROPERTIES (
'avro.schema.literal'='{
  "type" : "record",
  "name" : "student_marks",
  "namespace" : "com.gowtham.avro",
  "fields" : [ {
  "name" : "student_id",
  "type" : "int"
  }, {
  "name" : "subject_id",
  "type" : "int"
  }, {
  "name" : "marks",
  "type" : "int"
  } ,{
  "name" : "add_new",
  "type" : ["null","int"],
 "default": null
  } , {
  "name" : "add_new2",
  "type" : ["null","int"],
 "default": null
  } ,
   {
  "name" : "intadd",
  "type" : ["null","int"],
 "default": null
  } ,
   {
  "name" : "intadd2",
  "type" : ["null","int"],
 "default": null
  }]
}');
