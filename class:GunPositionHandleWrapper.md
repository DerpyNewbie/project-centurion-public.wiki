## Overview

GunPositionHandleWrapper wraps custom [[Gun Position Handle|Gun Position Handle]] class and makes easier to interact inside [[Gun|class:Gun]]

## Methods

Method Name    | Description
 ------------- | ----------
IsInHand       | Returns [[PositionHandle\|Gun Position Handle]]'s [[GunHandle\|class:GunHandle]] is picked up or not
IsActive       | Returns [[PositionHandle\|Gun Position Handle]]'s active or not
SetOwner       | Sets Owner for current [[PositionHandle\|Gun Position Handle]]
MoveToPosition | Moves [[TriggerHandle\|class:GunHandle]] to specified position
TryGetHandle   | Tries to get [[GunHandle\|class:GunHandle]] from current [[PositionHandle\|Gun Position Handle]] by `Handle Type ID`
TryGetHandleType | Tries to get [[GunHandle\|class:GunHandle]]'s `Handle Type ID`

## Handle Type ID (Int)

Handle Type ID is basically enum. but because Udon does not support user-defined enum, it's just an integer!

Handle Name | Description            | Handle ID
 ---------- | ---------------------- | --------
HT_NONE     | null or invalid handle | 0
HT_TRIGGER  | trigger handle         | 1
HT_GRIP     | grip handle            | 2
HT_PIVOT    | handles that [[PositionHandle\|Gun Position Handle]] is using for pivot position | 3
HT_CUSTOM   | handles that are not for [[PositionHandle\|Gun Position Handle]]                 | 4