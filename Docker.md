## MAx

C:\Users\Max\docker

docker run -d -p 8888:8888 -v /c/docker/user/max/pyspark_jupyter --name spark jupyter/pyspark-notebook

### Linux
```
docker run -p 8888:8888 -v `pwd`:/home/jovyan/work --name spark jupyter/pyspark-notebook
```
### Win10
```
docker run -p 8888:8888 -v /c/Users/Max/docker/jupyter:/home/jovyan/work --name spark jupyter/pyspark-notebook
```
### Reference

URL

https://www.youtube.com/watch?v=PtT32MW2j9c

#### https://jonnylangefeld.github.io/learning/Docker/How%2Bto%2BDocker.html