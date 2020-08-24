This procedure explain how to create and push a docker image on Azure docker container registry

The Container registry name is: **genocsregistry**

The Container registry path is: ***genocsregistry.azurecr.io***


``` bash 
docker build -t genocsregistry.democontainer .

az acr login --name genocsregistry
docker login genocsregistry.azurecr.io

docker tag genocs.democontainer genocsregistry.azurecr.io/genocs.democontainer:v1
docker push genocsregistry.azurecr.io/genocs.democontainer:v1
docker pull genocsregistry.azurecr.io/genocs.democontainer:v1

```
How to run the container

``` bash 
docker run -p 89:80 -d --name democontainer-instance genocsregistry.azurecr.io/genocs.democontainer:v1
```
