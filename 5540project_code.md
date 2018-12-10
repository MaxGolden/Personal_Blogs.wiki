
Keyword: beer.

1) Top brands by social media presence (retweets, tweets, followers, or tweet counts)
Jason
2) Top Hashtagged beers/beer brands
Max
3) Time series beer tweets by sporting events/other large beer consumption activites (Octoberfest)
Jack

```scala
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")
val temp = spark.sql("SELECT date_trunc('day', TO_TIMESTAMP(timestamp_ms/1000)) AS timee, COUNT(*) AS countt FROM tweets GROUP BY date_trunc('day', TO_TIMESTAMP(timestamp_ms/1000)) ORDER BY timee")
temp.show()
temp.coalesce(1).write.json("/tweetCountByDate")
```

```
val temp_max = spark.spl("SELECT user.name, user.followers_count, user.description, user.favourites_count FROM brands where brands.url != 'null' and verified = true")

```
4) Top beers/brands by locality
Jason
5) Top verified twitter users that drink/hashtag/tweet about beer
Max
6) Statistics regarding beer tweets with multimedia
Jack
```scala
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/tweets.json")
df.createOrReplaceTempView("tweets")
val temp_multimedia = spark.sql("SELECT DISTINCT entities.media.media_url[0] FROM tweets WHERE entities.media.media_url IS NOT null")
temp.show()
temp.coalesce(1).write.json("/mediaUrls")
```

SELECT DISTINCT entities.media.media_url[0] FROM tweets 
WHERE entities.media.media_url IS NOT null

7) Beer by language (e.g. what are the top beers for tweets by a given language?)
Max
8) User mentions / brand mentions
Jason and Jack
9) Tweets by hour
```scala
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/tweets.json")
df.createOrReplaceTempView("tweets")
val temp_hour = spark.sql("SELECT date_trunc('hour', TO_TIMESTAMP(timestamp_ms/1000)) AS timee, COUNT(*) AS countt FROM tweets GROUP BY date_trunc('hour', TO_TIMESTAMP(timestamp_ms/1000)) ORDER BY timee")
temp.show()
temp.coalesce(1).write.json("/tweetCountByHour")
```

1) Top brands by social media presence (retweets, tweets, followers, or tweet counts)

```python
brands = jsonData.select('user.name', 'user.followers_count', 'user.verified', 'user.url', 'user.description', 'user.favourites_count')
brands.createOrReplaceTempView("brands")
brandsDF = spark.sql("SELECT brands.name, brands.followers_count, brands.description, brands.favourites_count FROM brands where brands.url != 'null' and verified = true")
brandsDF = brandsDF.filter(brandsDF.description.contains('21+') | brandsDF.name.contains('Brew'))

brandcounts = brandsDF.groupBy('name').count()
brands = brandsDF.dropDuplicates(['name']).drop('description')
Brands = brandcounts.join(brands, on='name')
Brands.show(50)
```
8) User mentions / brand mentions
```python
mentions = jsonData.select(explode("entities.user_mentions").alias("mentions")).\
select("mentions.name")
mentions = mentions.dropna()
MentionCounts = mentions.groupBy('name').count()
BrandsTrim = Brands.select('name')
BrMentions = BrandsTrim.join(MentionCounts, on='name')
BrMentions.show(50)
```
#### Top Beer Brands by Locality

```python
places = jsonData.select("place", explode("entities.user_mentions").alias("mentions")).\
select("mentions.name", "place.country")
places = places.dropna().groupBy('name', 'country').count()
BrandsTrim2 = Brands.drop('count')
Locality = places.join(BrandsTrim2, on='name')
Locality.sort(f.desc('country')).show(50)
```
#### 2. Top Hashtagged beers/beer brands


Max
#### 5. Top verified twitter users that drink/hashtag/tweet about beer
Max
#### 7.  Beer by language (e.g. what are the top beers for tweets by a given language?)
Max

