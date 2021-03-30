Welcome to the GTAV-Stunt-Track wiki! (just keeping notes, this isnt a base for public)

The baseclass for the entity is gmod_stunt_tube_baseentity.
As it is only a baseclass, GetClass() will still return the entity folder name as the class.

You can do ent.Class to return the baseclass entity as a workaround.

--

spawning a tube on another tube will cause the tube to spawn and position itself after the aimed one

the y axis in ent.ExitPoint is the roll of the pipe, change that to rotate the pipe left and right
the x axis is only so the pipe lines up with the prev one
the z axis is left and right
can not go above 90~ with some axises, itll break

-- 

Getting the endpoints position:
ent:GetPointA() - the beginning of the pipe position in world
ent:GetPointB() - the exit of the pipe position in world

Getting the endpoints rotation is harder:
```	if tr.Entity.Class == "gmod_stunt_tube_baseentity" then```
		```local pls = self:GetAngles()```
		```pls:RotateAroundAxis( self:GetRight(), -ent.ExitAngle.x )```
		```self:SetAngles(pls)```

		```local pls = self:GetAngles()```
		```pls:RotateAroundAxis( self:GetForward(), -ent.ExitAngle.y )```
		```self:SetAngles(pls)```
		
		```local pls = self:GetAngles()```
		```pls:RotateAroundAxis( self:GetUp(), -ent.ExitAngle.z )```
		```self:SetAngles(pls)```
	```end```

so cant really get it withouot doing that, prolly fix later, if you dont set angles or store them somewhere it breaks


idk what else to write here
it supports proxy color tool and has all the rockstar editor skins/color schemes in its properties menu



