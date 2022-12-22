# Bem vindo a wiki do Mini2dGameEngine!



## Hierarquia

```mermaid
graph TD;
    Game-->enttHandler;
    enttHandler-->componentHandler;
    componentHandler-->Components;
    enttHandler-->Systems;
    Systems-->Components;


    
```