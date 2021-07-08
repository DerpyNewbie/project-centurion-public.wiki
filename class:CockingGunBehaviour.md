## Overview

CockingGunBehaviour defines cocking-able gun behaviour

## Parameters

Parameter Name | Description
 ------------- | -----------
Delay          | Delay for limiting maximum RPM (so you can't shoot as much as you can by clicking faster)
Particle       | (OBSOLETE: use [[GunBulletShooter\|class:GunBulletShooter]] instead) Bullet-like ParticleSystem emitter
Shooter        | [[GunBulletShooter\|class:GunBulletShooter]] used to shoot bullet
Cocking Animator | Animator for cocking animations
Cocking Handle   | [[GunHandle\|class:GunHandle]] for cocking interaction
Can Cock After Cocking | Behaves like pump shotgun or handgun slide?
Is Blowback            | Loads bullet automatically after shoot or not?
Cocking Position       | Cocking Handle's idle position (calculates progress from this position)
Cocking Handle Adjust Drop Pos | Should adjust cocking handle's drop position? (used if Cocking Position and expected drop position is different like bolt-action)
Cocking Handle Drop Pos | If Cocking Handle Adjust Drop Pos is true, adjusts drop position on this transforms Z axis
Cocking Handle Min Z    | If Cocking Handle Adjust Drop Pos is true, adjusts drop position's Z coords inside this min range
Cocking Handle Max Z    | If Cocking Handle Adjust Drop Pos is true, adjusts drop position's Z coords inside this max range
Cocking Length          | Max cocking length in meters
Cocking Margin          | Pulling length movability margin
Cocking Require Twist   | Does Cocking require twisting like bolt-action?
Cocking Twist Angle Offset | Twist angle offset in Z axis (Adjust this to fit 0 ~ x value)
Cocking Twist Max Angle    | Twist angle in Z axis (Ready-To-Shoot position)
Cocking Twist Min Angle    | Twist angle in Z axis (Ready-To-Pull position)
Cocking Twist Margin       | Twist angle movability margin
Cocking Auto Load Margin   | Bullet load margin
Cocking Twist Auto Load Margin | Auto-Twisting margin
Allow Desktop Cocking      | Allow Desktop's one-key cocking?
Cocking Key                | Cocking Key for Desktop Cocking
Cocking Time               | Cocking Time for Desktop Cocking
Behaviour Audio            | [[GunBehaviourAudio\|class:GunBehaviourAudio]] used to play audio
Shooting Haptic       | [[GunHaptic\|class:GunHaptic]] used on shooting
Shooting Empty Haptic | [[GunHaptic\|class:GunHaptic]] used on empty shooting
Cocking Pull Haptic   | [[GunHaptic\|class:GunHaptic]] used on cocking pulling
Cocking Twist Haptic  | [[GunHaptic\|class:GunHaptic]] used on twisting
Cocking Done Haptic   | [[GunHaptic\|class:GunHaptic]] used on done cocking
Debug Has Bullet                      | if false, it simulates when bullet's are not in magazine
Debug Allow State Update On Non Owner | if true, Allows state changing on remote picked up gun
Debug Log State                       | if true, Logs current state



