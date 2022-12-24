

# Exemplo
A seguir mostrarei um exemplo da hierarquia de uma entidade

## Hierarquia

```mermaid
flowchart TD;



EntityMaster --> Cube;
Cube --> ComponentHandler;
ComponentHandler --> C_RenderSprite;
ComponentHandler --> C_Collider2d;
ComponentHandler --> C_Physics2d;


```