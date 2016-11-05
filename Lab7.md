**Question:**

Development of Simple Kafka -Storm Application 
 1. Implement  a  client  application  for  your  video  data,  where  the  features,  key  frame  and metadata is extracted and sent over to Storm using Kafka.  
 2. The Storm performs different analytics such as number of key frame, number of sift features for particular video on the data received from the Kafka Spout.  Make sure to have multiple bolts to perform different analytics.

**Description:**

At the client end a video is consumed and the key frames are identified. Then The key frames are decoded and concatenated into one string with Comma(,) as delimeter. The whole string is now send by the Kafka Producer. At the server end kafka Consumer will consume and give to Storm Spout. The Storm Spout will send it to two other bolts which are running in parallel. The two parallel bolts are "First Bolt" and "Second Bolt". In the First Bolt the whole message is divided based on the delimiter and the count of the frames is calculated. In the second bolt Word Count calculation is done. The two results are then aggregated in the aggregation bolt called "Third Bolt". The Third Bolt will then produce this message. At the other end the Kafka Consumer will consume it and store in the MongoDB.

**Panapto Video:**

https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=4405dd6a-7c4a-4286-8886-b6b5b7da7e70