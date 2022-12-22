Bem vindo a wiki do Mini2dGameEngine!



# Hierarquia

```mermaid
classDiagram

class Game {
EnttHandler enttHandler
Global *global

beforePlay()
beginPlay()
process()
draw()
endGame()
}

class EnttHandler{
std::vector<std::shared_ptr<EntityMaster>> entityVec
	Global* global;

	beforePlay();
	beginPlay();
	physicsProcess();
	process();
	draw();
	endGame();

	addEntt(std::shared_ptr<EntityMaster> entity);
	deleteEntt(int enttId);
	getEntityAt(int index)
	getEntityVecSize()

}
class ComponentHandler{
	myMath::Transform transform;
	std::vector<std::shared_ptr<ComponentMaster>> componentVec;
	Global* global;

	beforePlay();
	beginPlay();
	process();
	draw();
	endGame();
	addComponent(std::shared_ptr<ComponentMaster> component);
}

class ComponentMaster{
	bool controlsTransform
	myMath::Transform transform
	Global* global

 beforePlay()
 beginPlay()
 process()
 processDeltaTime(double deltaTime)
 endGame()
 draw()

 getTransform()
 setTransform(myMath::Transform _transform)
}

class Systems{
  ...
}
class Components{
  ...
}

Game --> EnttHandler
EnttHandler--> ComponentHandler
EnttHandler--> Systems
Components--> Systems
Systems --> Components
ComponentMaster --> Components
ComponentHandler-->ComponentMaster

class ECS{
  ...
}
class components{
  ...
}
class systems{
  ...
}

class C_RenderSprite{
<<ComponentMaster>>
    sf::Vector2u tileCoordinate;
    sf::Vector2f dimension;
    sf::Vector2f pivotOffset
    sf::Vector2u spriteDimension
    sf::VertexArray vertexArr;
    sf::VertexArray quad;

    process();
    draw();
    setSpriteParameters(sf::Vector2u _dimensionInPixels);
    setPivotOffset(sf::Vector2f offset);
    updateVertexPosition();

}
class C_Physics2d{
<<ComponentMaster>>
    bool isSolid
    float mass
    sf::Vector2f gravity 
    myMath::Transform transform;
    myMath::Transform lastTransform;
    std::shared_ptr<C_Collider2d> collider;
    sf::Vector2f speed;
    sf::Vector2f acceleration
    double rotationSpeed
    bool* isDynamic;


    process() ;
    processDeltaTime(double deltaTime) ;
    getSpeed()
    getRotationSpeed()
    getIsDynamic()
    getTransform();
    setPosition(sf::Vector2f newPosition)
    setRotation(double newRotation);
    setSpeed(sf::Vector2f newSpeed)
    setRotationSpeed(double newRotationSpeed)
    accelerate(sf::Vector2f _acceleration);
    updatePosition(double deltaTime);
    applyGravity();
}

class S_Collision2d{
	runCollisionSystem(std::vector<std::shared_ptr<C_Physics2d>> physicsCompVec, double dt, Global* global);

}


ECS --> components
ECS --> systems

components --> C_RenderSprite
components --> C_Physics2d
components --> C_Collider2d


systems --> S_Collision2d

S_Collision2d --> C_Physics2d 
S_Collision2d --> C_Collider2d





    
```