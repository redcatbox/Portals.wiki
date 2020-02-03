# Introduction

This tutorial describes how to setup simple portals in Unreal Engine 4.
Main purpose is to explain theoretical techniques and cases of portals logic, math, and its usage on practice. And to make you understand all its pros and cons, before you start to developing game about portals.

**Note:** This tutorial uses render to texture portals rendering method and blueprints programming.

# Math

In editor/game you will use portals as simple placeable actors, and link them to each other to make portals pairs - current portal and target portal.
Here you need to remember that target portal have the same local axes as current.
You can think that target portal should work like current portal, rotated by 180 degrees on Yaw, but this is mistake.
It must work like current portal, mirrored by its local X and Y axes.

![SP_math01.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_math01.jpg)

Portals look like mirrors, but work like windows. Light ray becomes mirrored after passing through the mirror, but saves original direction after passing through the portal.

![SP_math02.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_math02.jpg)

## Basic portals math functions

To understand portals math, you need to know how to transform direction and location from current to target portal.

To transform direction, convert it into current portal local space, mirror by X and Y vectors, and convert into world space from target portal.

To transform location, convert it into current portal local space with mirrored X and Y axes, and convert into world space from target portal.

Here is basic portals functions:

**PortalConvertDirection** - converts specified direction vector from current to target portal.

![pfb_01.jpg](https://github.com/redcatbox/Portals/blob/pictures/pfb_01.jpg)

**PortalConvertLocation** - converts specified location from current to target portal.

![pfb_02.jpg](https://github.com/redcatbox/Portals/blob/pictures/pfb_02.jpg)

**PortalConvertLocationMirrored** - converts specified location from current to target portal as mirrored to target portal.

![pfb_03.jpg](https://github.com/redcatbox/Portals/blob/pictures/pfb_03.jpg)

**PortalConvertRotation** - converts specified rotator from current to target portal (converts rotation X and Y vectors as directions, and makes new rotator).

![pfb_04.jpg](https://github.com/redcatbox/Portals/blob/pictures/pfb_04.jpg)

**PortalConvertVelocity** - converts specified velocity vector with its size from current to target portal.

![pfb_05.jpg](https://github.com/redcatbox/Portals/blob/pictures/pfb_05.jpg)

## Tracing portals

Now, let’s make simple line trace through the portal:
- Make line trace from weapon/camera/etc, and check if it hits portal actor;
- Convert trace direction to get new trace direction;
- Get hit location and convert to get new trace start location;
- Calculate new trace end location and make new line trace.

![SP_trace01.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_trace01.jpg)

You will get traces, incoming into current portal, and outgoing from target one with the same hit location and direction.

![SP_trace02.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_trace02.jpg)

Using this in some recursive function allows you to trace through as many portals as you wish.

![SP_trace03.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_trace03.jpg)

# Rendering portals

I know two methods to render portals - render to texture, and render using stencil buffer.
For now, I don’t know any way to use stencil buffer in UE4 for that purpose, so, this tutorial describes method of render to texture.
Purpose of this method is to render portal view, using scene capture component, relatively to player’s camera and target portal, and map rendered texture to portal surface with screen aligned UVs.

## Portal Actor

It is a little tricky to sync mirrors/portals render with player's camera.

1. There are few TickGroups to update Actor's Tick function. PlanarReflectionComponent uses TickGroup = TG_DuringPhysics, which is strange for me, because official documentation (https://docs.unrealengine.com/en-us/Programming/UnrealArchitecture/Actors/Ticking) says that cameras are updated in some "n/a" group, between TG_PostPhysics and TG_PostUpdateWork.
So, to get portal view synchronized with player camera, set Actor TickGroup = TG_PostUpdateWork.

![SP_TickGroup.png](https://github.com/redcatbox/Portals/blob/pictures/SP_TickGroup.png)

2. Capture scene only after SceneCaptureComponent transform is updated.

3. Optionallly, add PlayerCameraManager as TickPrerequisiteActor.

## Setup SceneCaptureComponent2D
Create blueprint for portal actor and add SceneCaptureComponent2D (SCC) to it.
SCC should use global clip plane to cut objects between itself and portal surface, so enable it in project and in SCC settings.

Project Settings:

![SP_clipplane_project.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_clipplane_project.jpg)

SceneCaptureComponent2D:

![SP_clipplane_SCC.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_clipplane_SCC.jpg)

Create simple portal material:

![SP_M_Portal.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_M_Portal.jpg)

Create render target texture, set it as render target for SCC.
Create dynamic material instance from portal material and set it’s RT parameter as render target texture.

![SP_SCCInit.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_SCCInit.jpg)

## Update SceneCaptureComponent2D

SCC, or portal camera, should render scene in front of target portal, so you can see it in current portal.
As with line trace, here you also need to make 2 operations - convert location and direction from current to target portal:
- Set SCC clip plane from target portal location and forward vector;
- Get player camera world location and convert with PortalConvertLocation function;
- Get player camera rotation and convert with PortalConvertRotation function.

![SP_SCCupdate.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_SCCupdate.jpg)

With this setup it doesn’t matter how portals oriented in space. It is only limited by your perception.

![SP_SCC_final.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_SCC_final.jpg)

# Optimization

Well, any object can use render by distance, and some planar object can use render by orientation towards camera direction.

CheckVisibilityByDistance

![SP_OptDistance.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_OptDistance.jpg)

CheckVisibilityByDirection

![SP_OptDirection.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_OptDirection.jpg)

Check for both options

![SP_OptCheck.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_OptCheck.jpg)

## Limitations

1. To make good quality of portal view, it’s render target resolution must be equal to screen resolution.

2. There is no anti-aliasing of render target texture, so maybe you need to add some blur/distortion effects to portal material.

3. With this setup you can’t achieve recursive portals rendering, because render target texture mapped on portal surface by screen aligned UV coordinates, and through current portal you can see only current portal.
So, try to avoid situations when portals from one pair can be seen through each other.

![SP_recursive.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_recursive.jpg)

4. Almost the same with portals from another portals pair.
Imagine situation, when you can see some objects through 2 portals pairs.

![SP_21.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_21.jpg)

This is what you will get in this case:

![SP_23.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_23.jpg)

It looks like portal from another pair calculates its view in wrong way.
Yes, it’s because portals uses player’s camera world coordinates to calculate their view, and it means that with this setup portals can be seen only through player’s camera camera. Portals doesn’t know that you look at them through other portals or cameras.
Well, I think there is nothing impossible with programming, and you can implement how to set any other camera you want to calculate portal view from, for some specific situations.
But, as you can see on picture - it is possible to see violet portal through the player’s camera and some other portal at the same time:

5. Light cannot pass through portal, and lit meshes will look different during passing. And there is no good way to fix that. You can try some fake lightning, or custom lightning model, or even light source attached to mesh with specific lightning channels.

Well, I think in really near future it will be possible to use some ray tracing rendering method in realtime, and render any portal view without any limits.

# Teleportation

When player overlaps current portal surface, you teleport him to target portal. And remember that character must never overlap more than one portal at the same time.

Simplest case here is when portals are oriented vertically.
This requires some additional offset in destination area, to prevent player from overlapping target portal right after teleportation, and cause teleportation back.

Also, remember that camera has its near clip plane distance = 10 uu, so try to teleport player at least from that distance to prevent portal clipping.

Here you have next options:
- Teleport to the center of target portal;
- Teleport to “mirrored” location with the same rotation;
- Teleport relatively to previous direction.

![SP_telep_01.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_telep_01.jpg)

It looks like 3rd one is more accurate, because it stores view direction. But in case of player forward vector is parallel to portal surface, it will teleport player into infinity!

![SP_telep_02.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_telep_02.jpg)

So, for simple teleportation place portals only vertically, like doors or passes, and use teleport to mirrored location.

More difficult situation when portals is freely oriented.
In this case you can’t just teleport player to relative location even with additional offset, because he can still overlap target portal.

![SP_telep_03.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_telep_03.jpg)

Here you need to make some additional calculations to normally fit character's capsule in destination area. For example, trace capsule in destination point, trace again with some offset if it overlapping portal or something else, and so on…

One more advanced case is a smooth teleportation, when the camera can pass first, when player’s mesh appear on the both sides and so on...
In this case you need to check portal’s overlapping every tick, track its relative location/rotation, and create a copy of your character on both sides…
Well, first of all try to apply transformed coordinates to camera only.

As you can see, all this cases is about simple first person character, and there are many other situations with third person camera, 6-DOF movement and so on...


# Momentum

Momentum (or kinetic energy) must be retained through portals.
In simple words - you should store previous velocity before teleportation, and apply transformed velocity after.

During movement, if portals oriented one to another, character’s direction vector and velocity vector are the same before and after teleportation.

![SP_vel_01.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_vel_01.jpg)

If portals oriented in some different way, direction vector changes during teleportation, but, for some time, velocity vector is still the same, and it affects movement. So, after teleportation, you will see some additional movement to the previous movement direction.

![SP_vel_02.jpg](https://github.com/redcatbox/Portals/blob/pictures/SP_vel_02.jpg)

To avoid this, you can convert object velocity and try to apply it as new velocity or impulse. I’m didn't get good results with this, but I hope you will go further in this implementation.

# Related Links

1. Narbacular Drop - Technical Design Document - DigiPen

[https://www.digipen.edu/fileadmin/website_data/gallery/game_websites/NarbacularDrop/documents/narbacular_drop_technical_design_document.pdf](https://www.digipen.edu/fileadmin/website_data/gallery/game_websites/NarbacularDrop/documents/narbacular_drop_technical_design_document.pdf)

2. Non Euclidean Room – Postmortem

[http://ludumdare.com/compo/2016/12/23/non-euclidean-room-postmortem/](http://ludumdare.com/compo/2016/12/23/non-euclidean-room-postmortem/)

3. [PLUGIN] Free Portal Mechanics by FTC

[https://forums.unrealengine.com/community/released-projects/119134-free-portal-mechanics](https://forums.unrealengine.com/community/released-projects/119134-free-portal-mechanics)

4. Creating seamless Portals in Unreal Engine 4 by Froyok

[https://www.froyok.fr/blog/2019-03-creating-seamless-portals-in-unreal-engine-4](https://www.froyok.fr/blog/2019-03-creating-seamless-portals-in-unreal-engine-4)

5. Unreal Engine 4 Seamless Portal by Skjolbir

[https://www.youtube.com/watch?v=j7rYvPtuEFg](https://www.youtube.com/watch?v=j7rYvPtuEFg)

6. Rendering recursive portals with OpenGL

[http://th0mas.nl/2013/05/19/rendering-recursive-portals-with-opengl/](http://th0mas.nl/2013/05/19/rendering-recursive-portals-with-opengl/)

7. OpenGL Programming/Mini-Portal Recursive

[https://en.wikibooks.org/wiki/OpenGL_Programming/Mini-Portal_Recursive](https://en.wikibooks.org/wiki/OpenGL_Programming/Mini-Portal_Recursive)