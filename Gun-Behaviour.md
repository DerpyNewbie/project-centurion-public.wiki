## What is Gun *Behaviour*?

Gun Behaviour is U# Class that specifies what does happen when interact has occurred on [[Gun Handle|class:GunHandle]]  
position handle script are wrapped in [[Gun Behaviour Wrapper|class:GunBehaviourWrapper]] for [[Gun|class:Gun]] class

## Okay, But how does it work?

Gun Behaviour works using event methods!

## Pre-made Gun Behaviours

* [[Default Gun Behaviour|class:DefaultGunBehaviour]]
* [[Cocking Gun Behaviour|class:CockingGunBehaviour]]

## Supported Events

Event Name             | Triggers When                | Has Hand Info
 --------------------- | ---------------------------- | ----
Shoot                  | Trigger Handle has used      | No
OnCustomHandlePickup   | Custom Handle has picked up  | Yes
OnCustomHandleTrigger  | Custom Handle has used       | Yes
OnCustomHandleDrop     | Custom Handle has dropped    | Yes
OnTriggerHandlePickup  | Trigger Handle has picked up | Yes
OnTriggerHandleTrigger | Trigger Handle has used      | Yes
OnTriggerHandleDrop    | Trigger Handle has dropped   | Yes
OnGripHandlePickup     | Grip Handle has picked up    | Yes
OnGripHandleTrigger    | Grip Handle has used         | Yes
OnGripHandleDrop       | Grip Handle has dropped      | Yes
OnGunPickup            | Gun itself has picked up     | No
OnGunDrop              | Gun itself has dropped       | No
###### if Has Hand Info is yes, events can have suffix that specifies which hand (Left, Right, None) has triggered that event.