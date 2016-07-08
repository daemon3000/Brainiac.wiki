## AI Agent
The _AIAgent_ component is responsible for running the _Behaviour Tree_(assuming the update mode is not set to _Manual_).
* Behaviour Tree - A reference to a behaviour tree asset.
* Body - The root game-object of the character.
* Update Mode - Controls how the Behaviour Tree will be updated. You have three choices: **Every Frame**, **At Interval** or **Manual**. If you set the update mode to **Manual** you will need to call the [_AIAgent.Tick_](Scripting) method from a custom script.

If the _Debug_ mode is on the game will be paused when the Behaviour Tree hits a [breakpoint](BehaviourTreeEditor).
You can press the _Edit_ button to open the [Behaviour Tree Editor](BehaviourTreeEditor).

## Blackboard
The _Blackboard_ is a place where you can store variables and then read(or write) those variables in your custom [_Behaviour Nodes_](BehaviourTree). Think of a _Blackboard_ as the agent's memory. When you add an _AIAgent_ component to a game-object, a _Blackboard_ component will be automatically added as well. You can't remove the _Blackboard_ component as long as an _AIAgent_ component is present.

A _Blackboard_ can store any type of variable but in the _Inspector_ you can only add the following types of variables due to serialization limitations: **Boolean**, **Integer**, **Float**, **String**, **Vector2**, **Vector3**, **GameObject**, **UnityEngine.Object(for assets)**.


See Also: [Behaviour Tree](BehaviourTree), [Behaviour Tree Editor](BehaviourTreeEditor), [Scripting](Scripting)