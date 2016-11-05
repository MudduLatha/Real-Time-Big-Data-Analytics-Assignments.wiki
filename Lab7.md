**Question:**

**Description:**

At the client end a video is consumed and the key frames are identified. Then The key frames are decoded and concatenated into one string with Comma(,) as delimeter. The whole string is now send by the producer. At the server end kafka Consumer will consume and give to Storm Spout. The Kafka Spout will send it to two other bolts which are running in parallel. Thw two parallel bolts are "First Bolt" and "Second Bolt". In the First Bolt the whole message is divided based on the delimeter and the count od the frames is calculated. In the second bolt Word Count calculation is done. The two results are then aggregated in the aggregation bolt called "Third Bolt". The Third Bolt will then produce this message. At the other end the Kafka Consumer will consume it and store in the MongoDB.

**Panapto Video:**