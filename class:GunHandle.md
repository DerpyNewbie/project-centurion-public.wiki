## Overview

Gun Handle is an way to interact with [[Gun System|Gun System]] using `VRC_Pickup` component

## How does it work?

### Logic flow

when Gun Handle is not picked up,
it'll stick to it's `target position` with specified offsets on `Update()`

When Gun Handle is picked up, 

1. wakes up itself
1. calls [[Gun|class:Gun]]'s `OnHandlePickup` with self reference and picked up hand specified
1. calls custom callback(UdonSharpBehaviour) with `{prefix}OnHandlePickup`

### Sleep feature

When Gun Handle is not picked up and `target` is not moving for about 30 seconds,  
it'll be on sleep state which will make Gun Handle not stick to target position.

To make sleeping Gun Handle stick to it's rest position, use `WakeUp()` to wake Gun Handle up again.