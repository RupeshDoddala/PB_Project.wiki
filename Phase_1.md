**Team mate 1:** Rahul Reddy Yeva

**Id_1:** 16231559

**Team mate 2:** Rupesh Sai Ram Doddala

**Id_2:** 16272957

**Team mate 1:** Tejaswi Aya

**Id_3:** 16278799




**Steps followed for Phase 1 and the artifacts :**

**Hadoop:**

**->**  Initially retrieved the data from twitter data ("The targeted person is **Cristiano Ronaldo**") using an API called tweepy.

[Tweepy API to retreive data](https://github.com/RupeshDoddala/PB_Project/blob/master/Phase_1/pb_project_inc1.py)

**->**  The retrieved data was stored in a json file initially.

[Json file with twitter data](https://github.com/RupeshDoddala/PB_Project/blob/master/Phase_1/twitter_data.json)

**->**  Extracted hashtags using command line json processor. Which is:

**_jq.entits.hashtags[].text twitter_data.JSON > twitter_hashtag_data.txt_**

The output is [after removing hashtag data](https://github.com/RupeshDoddala/PB_Project/blob/master/Phase_1/twitter_hashtag_data.txt)

->  Executed the word count example using the jar file consists of word count program.

-> The output is [Output in hadoop](https://github.com/RupeshDoddala/PB_Project/blob/master/Phase_1/twitter_wc.txt/part-r-00000)

->  [The log file for hadoop](https://github.com/RupeshDoddala/PB_Project/blob/master/Phase_1/hadoop-root-datanode-master.log)




**Spark:**

**->**  Scala was installed initially.

**->**  The word count example was executed in the scala shell and gave output by dividing data into two batch file.

[Output in spark #1](https://github.com/RupeshDoddala/PB_Project/blob/master/Phase_1/twitter_spark_out.txt/part-00000)

[Outputin spark #2](https://github.com/RupeshDoddala/PB_Project/blob/master/Phase_1/twitter_spark_out.txt/part-00001)



**For the whole phase 1 review:** [Git hub link for review all phase 1 files of our project](https://github.com/RupeshDoddala/PB_Project/tree/master/Phase_1)