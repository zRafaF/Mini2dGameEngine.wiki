# Componentes

Componentes dão propriedades a uma entidade, uma entidade pode conter inúmeros componentes.

Todos os componentes herdam da classe `ComponentMaster`, e possuem um arbitro chamado de `ComponentHandler` o qual é responsável pela interação entre componentes.

## `C_RenderSprite`

O componente `C_RenderSprite` é responsável pela renderização de sprites no geral.

### Arquitetura gráfica

Os componentes da classe `C_RenderSprite` possuem acesso ao `render::RenderArray sceneBuffer`, este é um buffer de vértices que permite que inúmeros sprites sejam renderizados com apenas uma _draw call_.

Todos os **sprites** são retirados de um ou mais _tileMap_.

___

### `C_RenderSprite(Global* globalVariables, sf::Vector2u _tileCoordinate, sf::Vector2f _dimension, sf::Vector2u _spriteDimensionInPixels)`

Construtor do componente RenderSprite

| Parametro | Descrição |
|-----------|-----------|
|    globalVariables            |   Ponteiro para a variavel global        |
|    _tileCoordinate            |   Coordenada do canto **superior esquerdo** do sprite no _tileMap_ (em pixels) |
|    _dimension                 |   Dimenção do Sprite, Tamanho que o Sprite será renderizado na tela        |
|    _spriteDimensionInPixels   |   Dimenção do Sprite no _tileMap_
