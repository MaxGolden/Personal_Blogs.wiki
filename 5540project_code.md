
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
var brands = df.select("user.name", "user.followers_count", "user.verified", "user.url", "user.description", "user.favourites_count")
brands.createOrReplaceTempView("brands")
val brandsDF= spark.spl("SELECT brands.name, brands.followers_count, brands.description, brands.favourites_count FROM brands where brands.url != 'null' and verified = true")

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

```
val temp_max = spark.spl("SELECT user.name, user.followers_count, user.description, user.favourites_count FROM df where user.url != 'null' and user.verified = true")
var brands = df.select("user.name", "user.followers_count", "user.verified", "user.url", "user.description", "user.favourites_count")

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
#### 2. Top language tweets about beer

```
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")
val lang_count = spark.sql("SELECT user.lang as langs, COUNT(*) AS counts FROM tweets GROUP BY langs ORDER BY counts")
var lang = lang_count.orderBy(desc("counts"))
```
+-----+------+
|langs|counts|
+-----+------+
|   en| 93895|
|en-gb|  1810|
|   es|  1560|
|   ru|   964|
|   fr|   919|
val lang = spark.sql("SELECT user.lang, text, user.favourites_count FROM tweets")
var lang_n = lang .filter($"text".contains("beer"))
#### 5. Top favorited twitter users that drink/hashtag/tweet about beer

```scala
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")
val fav = spark.sql("SELECT user.name, text, user.favourites_count FROM tweets WHERE user.verified = true")
//val fav = spark.sql("SELECT user.name, text, user.favourites_count FROM tweets")

//hashtag
//val fav2 = spark.sql("SELECT user.name, text, user.favourites_count, entities.hashtags.text as hashtags FROM tweets")
//var fav3 = fav2.select(col("name"),col("text"),col("favourites_count"), explode(col("hashtags")).as("tags"))
//var fav_n = fav3.filter($"tags".contains("beer"))


var fav_new = fav.orderBy(desc("favourites_count"))
//fav.filter($"text".contains("beer")).show(10)
//var fav_n = fav.filter($"text".contains("beer")).show(10)
+------------------+----------------+
|              name|favourites_count|
+------------------+----------------+
|Nadya Zhexembayeva|          436737|
|     Scott Santens|          377786|
|Melissa Jo Peltier|          347315|
|            Buffer|          330224|
|      Charles Gaba|          314770|
```


Max
#### 7.  Beer by language (e.g. what are the top beers for tweets by a given language?)
Max
```
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")
val city = spark.sql("SELECT place.name as city FROM tweets WHERE place.place_type = 'city'")
val city = spark.sql("SELECT user.location as city FROM tweets WHERE user.location != 'null'")
city.createOrReplaceTempView("cityts")
val city = spark.sql("SELECT user.location as city, COUNT(*) AS counts FROM tweets GROUP BY city ORDER BY counts")
val city1 = spark.sql("SELECT city as city_name, COUNT(*) AS counts FROM cityts GROUP BY city_name ORDER BY counts")
var city2 = city1.orderBy(desc("counts"))
+-----------------+------+
|        city_name|counts|
+-----------------+------+
|    United States|  1986|
|  California, USA|   789|
|   Washington, DC|   678|
|              USA|   638|
|     New York, NY|   617|
|    Manhattan, NY|   565|
|  Los Angeles, CA|   560|
|  London, England|   527|
|           London|   520|
|San Francisco, CA|   464|

```

## MAX CODE

MAX

2) Beer by citys in all of the world Comparation

SPARK
```
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")

val city = spark.sql("SELECT user.location as city FROM tweets WHERE user.location != 'null' and user.location != 'United States' and  user.location != 'USA'")
city.createOrReplaceTempView("cityts")
val city_count = spark.sql("SELECT city as city_name, COUNT(*) AS counts FROM cityts GROUP BY city_name ORDER BY counts")
var city_count = city_count.orderBy(desc("counts"))
```

PYSPARK
```
import findspark
findspark.init()
import pyspark as ps
import warnings
from pyspark.sql import SQLContext

sc = ps.SparkContext('local[8]')
spark = SQLContext(sc)

import seaborn as sn
sn.set_style("darkgrid")
import matplotlib.pyplot as plt
import matplotlib.mlab as mlab

df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")

//val city = spark.sql("SELECT user.location as city FROM tweets WHERE user.location != 'null' and user.location != 'United States' and  user.location != 'USA'")
//city.createOrReplaceTempView("cityts")
//val city_count = spark.sql("SELECT city as city_name, COUNT(*) AS counts FROM cityts GROUP BY city_name ORDER BY counts")
//var city_count = city_count.orderBy(desc("counts"))

city = spark.sql("SELECT user.location as city FROM tweets WHERE user.location != 'null' and user.location != 'United States' and  user.location != 'USA'")
city.createOrReplaceTempView("citys")
city_count = city.groupBy('city').count()

city_count = city_count.toPandas()
Top_city = city_count.query('count > 340').reset_index().sort_values('count', ascending=False)
sn.barplot(x='count', y='city', data=Top_city)
```


5) Top favorited twitter who tweet about beer

SPARK
```
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")

val fav = spark.sql("SELECT user.name, text, user.favourites_count FROM tweets")
var fav_n = fav.filter($"text".contains("beer"))
var fav_new = fav_n.orderBy(desc("favourites_count"))
```

PYSPARK
```
import findspark
findspark.init()
import pyspark as ps
import warnings
from pyspark.sql import SQLContext

sc = ps.SparkContext('local[8]')
spark = SQLContext(sc)

import seaborn as sn
sn.set_style("darkgrid")
import matplotlib.pyplot as plt
import matplotlib.mlab as mlab

df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")

fav = spark.sql("SELECT user.name, text, user.favourites_count FROM tweets")
fav = fav.filter(fav.text.contains('beer'))
fav = fav.dropDuplicates(['name'])
fav.count()

fav = fav.toPandas()
Top_fav = fav.query('favourites_count > 1000').reset_index().sort_values('favourites_count', ascending=False)
sn.barplot(x='favourites_count', y='name', data=Top_fav)

```


7) Beer by language (Top tweet from different language except ENGLISH)

SPARK:
```
import org.apache.hadoop.fs.{FileSystem,Path}
FileSystem.get(sc.hadoopConfiguration).listStatus(new Path("hdfs://")).foreach(x => println(x.getPath))
val df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")
val lang_count = spark.sql("SELECT user.lang as langs, COUNT(*) AS counts FROM tweets GROUP BY langs ORDER BY counts")
var lang = lang_count.orderBy(desc("counts"))
```

PYSPARK
```
import findspark
findspark.init()
import pyspark as ps
import warnings
from pyspark.sql import SQLContext

sc = ps.SparkContext('local[8]')
spark = SQLContext(sc)

import seaborn as sn
sn.set_style("darkgrid")
import matplotlib.pyplot as plt
import matplotlib.mlab as mlab

df = spark.read.json("hdfs://localhost:9000/input_dir/tweets.json")
df.createOrReplaceTempView("tweets")

lang = spark.sql("SELECT user.lang as langs FROM tweets WHERE user.lang != 'en' and user.lang != 'en-gb' and user.lang != 'en-GB'")
lang_count = lang.groupBy('langs').count()
lang_count.count()

lang_count = lang_count.toPandas()
Top_lang = lang_count.query('count > 100').reset_index().sort_values('count', ascending=False)
sn.barplot(x='count', y='langs', data=Top_lang)

```
