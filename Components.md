# Componentes

Componentes dão propriedades a uma entidade, uma entidade pode conter inúmeros componentes.

Todos os componentes herdam da classe `ComponentMaster`, e possuem um arbitro chamado de `ComponentHandler` o qual é responsável pela interação entre componentes.

## `C_RenderSprite`

O componente `C_RenderSprite` é responsável pela renderização de sprites no geral.

### Arquitetura gráfica

Os componentes da classe `C_RenderSprite` possuem acesso ao `render::RenderArray sceneBuffer`, este é um buffer de vértices que permite que inúmeros sprites sejam renderizados com apenas uma _draw call_.

Todos os **sprites** são retirados de um ou mais _tileMap_.

___

### `C_RenderSprite(globalVariables, _tileCoordinate, _dimension, _spriteDimensionInPixels)`

Construtor do componente RenderSprite

| Parametro | Descrição |
|-----------|-----------|
|    Global* globalVariables            |   Ponteiro para a variavel global        |
|    sf::Vector2u _tileCoordinate            |   Coordenada do canto **superior esquerdo** do sprite no _tileMap_ (em pixels) |
|    sf::Vector2f _dimension                 |   Dimenção do Sprite, Tamanho que o Sprite será renderizado na tela        |
|    sf::Vector2u _spriteDimensionInPixels   |   Dimenção do Sprite no _tileMap_
