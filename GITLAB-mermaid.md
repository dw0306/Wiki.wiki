```mermaid
graph LR
    loApplication--> loController-->Repository--yaml-->MongoDB-->location
```


```mermaid
graph LR
    STS--> SNAPSHOT.jar
    subgraph Docker
    SNAPSHOT.jar & DockerFile--build-->Docker_image
--run--> container
    end
    
```