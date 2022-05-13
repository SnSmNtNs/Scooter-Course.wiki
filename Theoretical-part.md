## Installing Blender

I don's like the tutorials that start with how to install blender.  
Guess what im gonna show you how to do.  

Go to: https://www.blender.org/download/  
Press this:  
![image](https://user-images.githubusercontent.com/48511343/166470770-cf61e98f-8845-49f2-ab19-6eab6941a2e3.png)

Find the file in whatever folder you downloaded it into and launch it.  
Install like any other software. You're done.  

## Initial Setup

When you open blender for the first time you get a small square window in the middle of the screen.  
Its unique when you're **FIRST** starting blender. You dont need to change anything there.  
Its some initial settings you just cant be familiar with if you're just starting out.  
My personal preference is weird though, i have those changed because i got used to an older version of Blender where these settings were different by default. 

I'm gonna be explaining everything assuming you only changed the settings i told you to change.  
But to change something you need to first know where the settings are hiding. Ill show you that right now.  
Lets first close that initial square window (its called "Splash Screen" by the way).  
To do that just click somewhere outside of that window (which i outlined blue to be clear):

![image](https://user-images.githubusercontent.com/48511343/166473835-a137094b-28e3-48a4-aa2e-4a8de535198b.png)

Now lets go change a setting.  
The change that i want you to make will allow you to mess with the settings in any way you want knowing that if you restart Blender it will be back to normal.  
We're gonna disable autosaving of our settings basically.  
To do that go to Edit-Preferences-"Three-horisontal-Lines" and turn off the Auto-Save Preferences.  
(Preferences = Settings by the way)  
The "Save Preferences" button will appear. Press that and you're done.  
Whenever there is a "*" Symbol on that button it means that you have some unsaved preferences.  
Images to not allow you to get lost:  

![image](https://user-images.githubusercontent.com/48511343/166474941-4cbcbc33-69f8-4bbc-9f2c-770dcf89492f.png)
![image](https://user-images.githubusercontent.com/48511343/166476018-ccad049c-1c8f-4ab9-bae7-3840e5994301.png)

Done. Thats the initial setup done.  
We will be coming back and changing preferences as they need to be changed, so that i can properly explain why we do the changes that we do.  
But for now thats it on the setup.  

## Navigation

I like teaching in a way where it doesnt "take practice" to fully get a feel for something.  
For navigation its sadly not possible.  
Just accept it and push through, im aware its crazy uncomfortable, i was the worst at it, its not even funny.  
You just gotta get used to it.  
(Navigation is "moving and looking around" by the way)

### Basics

Press and hold your **MouseWheel** and move your mouse around to rotate your view around the viewcenter (ill explain whats viewcenter in a bit), which is right now in the same spot as the default cube.  
This type of movement is called "Orbiting" in the 3D modeling world.  
Here's how that should look like:  

![Orbiting Gif](https://user-images.githubusercontent.com/48511343/166496116-1021365f-92c0-4a4f-ad31-21717e402443.gif)

Now hold **Shift** and **MouseWheel** together and move your mouse. That will be moving your view and viewcenter (ill explain whats viewcenter in a bit).  
This type of movement is called "Panning".  
Here's how that should look like:

![Panning Gif](https://user-images.githubusercontent.com/48511343/166499931-b9de4cce-64b8-4107-87a7-84c41f541e12.gif)

Now scroll the **MouseWheel Up or Down** for zooming in and out of your viewcenter (ill explain whats viewcenter in a bit).
This is called... "Zooming". Nothing to overcomplicate here :D  
Here's how zooming in and out looks like in case its not obvious:  

![Zooming Gif](https://user-images.githubusercontent.com/48511343/166503480-ff4d20cc-df06-4764-9ee0-7e4a45491c7c.gif)

Another useful navigation option we have is orthographic views. Those are very useful when you need to look at your object straight on from one particular side.  
I have added a monkey to show this functionality because a cube looks the same from all 6 sides.  

You can press:  
**Numpad1** for front view,  
**Numpad3** for right fiew,  
**Numpad7** for top view.

Here's what that looks like:

![Ortho Views Gif](https://user-images.githubusercontent.com/48511343/166719376-0b4a25f0-d7ea-4325-82ce-3014791da974.gif)

### Viewcenter

So lets finally learn whats Viewcenter.  
To feel its presense a bit more first pan your camera away from the default cube somewhere.  
And then try orbiting it around.  
You should notice that your camera doesnt orbit around the cube anymore, it orbits around some invisible point in space.  
Let me show you what that looks like:

![Viewcenter demo](https://user-images.githubusercontent.com/48511343/166505132-47e33724-46eb-4e5b-bee1-6ea8c7279668.gif)

That invisible point is called Viewcenter.  
You always orbit around it (unless you change the preferences).  
And you always zoom into it, and you can not zoom in past it, your zooming will just slow down and stop if you try to.  
Here's me trying to zoom in as far as i can and viewcenter not letting me:  
(I have purposefully moved it into a spot where it would be obvious that the zooming stops)  
(Im scrolling the wheel up nonstop during the entire gif)

![Zoom stopping](https://user-images.githubusercontent.com/48511343/166505487-dbd68b24-e45e-445a-8de8-3831913ac280.gif)

So what do we do? the answer is simple. Move the viewcenter where we want it to be.  
This is kind of obscure and "advanced" but i think it will be benefitial to learn it right away. It makes navigation easier.  
To move the viewcenter press **Alt+Middlemouse** on any point of your model that you would like to move your viewcenter to.  
Since we just have the cube lets click one of its corners with **Alt+Middlemouse** to move the viewcenter to that corner.  
You should now zoom in and out and orbit around that corner you clicked.  
Here's what that looks like:

![Alt+MMB](https://user-images.githubusercontent.com/48511343/166506423-66937d65-99c4-469b-a08f-3c215903f2d4.gif)
 
That should be it on navigation. 

## Basic Objectmode Tools

In Blender we have different modes for different needs. By default Blender has Objectmode enabled.  
In this mode we can add, delete and manipulate our objects.  
This is what we're going to learn.

### Transforms

I will explain what "Transform" means in a moment.  
Lets first learn how to manipulate our objects.  

In the default blender scene you have 3 objects. A cube, a pointlight and a camera.  

![image](https://user-images.githubusercontent.com/48511343/166719726-20ed0983-d048-40ea-99dd-a50a32db293f.png)

Lets use those to figure out selecting.  

Leftclick any object to select it.
The outlines of it should become orange.  

![image](https://user-images.githubusercontent.com/48511343/166719894-20f3b49d-0878-40dc-82d6-714c4dd88227.png)

If you want to select multiple objects you just **Shift+leftclick** other objects to add them to your selection.  
You can also leftclick and drag over objects to "Box select" them all. Just like icons on your desktop or files in a folder.

![image](https://user-images.githubusercontent.com/48511343/166720052-89d01f6c-a888-4ee3-abd4-03669ff0c21d.png)

Now lets try moving.  
Select the cube and press **G** to start moving it (G for Grab).  
Now if you move your mouse you will see that the cube moves too.  **Leftclick** to confirm, **Esc** to cancel the movement.  

![Moving the cube Gif](https://user-images.githubusercontent.com/48511343/166720309-e6be593f-a948-48a5-8f1b-0ceaed1a6e50.gif)

If you mess with it for a while you will notice that its pretty uncomfortable to use. Because you cant really tell how the cube is moving in 3d space exactly.  
If you look at the top right of your 3D viewport you will see the gizmo representing the axes of the 3D space.  
The axes are called X, Y and Z ofcourse.  
Also notice the red and green lines in your 3D Viewport, those represent X and Y axes, and the Z is supposed to be blue but is hidden by default.  
On this image im pointing to the gizmo and both lines:  

![image](https://user-images.githubusercontent.com/48511343/166733930-7a766ed2-552a-4ea8-829e-356133c4d074.png)

We can lock our movement to those axes to get more control.  
Lets try moving our cube up and down, which means along the Z axis.  
Press **G then Z** and move your mouse.  
You will now see that your cube is only moving up and down.  
Here's what that looks like.  

![Moving up and down on the Z Gif](https://user-images.githubusercontent.com/48511343/166720703-3354e06d-5784-419f-87e1-948fb899fe79.gif)

Ofcourse you can press **G X** and **G Y** for restricting the movement to just X or Y axes.  

Another way you can restrict the movement is by not allowing the object to move on one of the 3 axes.  So for example it cant move along the Z but can move along X and Y.  
This will become useful whenever you want to slide something along a flat table surface for example.  
So say for example we dont want to move on the Z, but want to move on the other axes.  
That would be **G then Shift+Z**.  
Here's what that looks like:

![Shift+Z Gif](https://user-images.githubusercontent.com/48511343/166727944-ade8de65-7b9b-475f-b65e-daf6c0eb3613.gif)

Ofcourse **G Shift+X**, and **G Shift+Y** work the same.

Now that you know how to move, you can apply this knowledge to rotating and scaling.  

**R** to rotate.  
**S** to Scale.  

The rest is exactly the same.  
Want to rotate around the X? **R then X**.  
Want to scale on the Z? **S then Z**.  
Want to scale on everything but Y? **S then Shift+Y**.  
One small exception is with rotating. **RX**, **RY**, and **RZ** are the same exact things as **R Shift+X**, **R Shift+Y** and **R Shift+Z**.  

What you can also do is enter exact numbers as youre moving, rotating and scaling.  
If you press **G X 5 Leftclick (or Enter, same thing)** for example, your object will move 5 units on the X axis (type -5 to move in the other direction). The default cube is 2 by 2 by 2 units for reference. One unit is one meter by default.  
If you press **S X 2 Enter** your object will become 2 times as big on the X axis.  
If you press **R X 30 Enter** your object will rotate 30 degrees around the X axis.  
All the other combinations of axes and operations also work ofcourse.  
You can enter those numbers either after pressing a shortcut or in the so called N-panel.  
Press **N** to open it and search for the Transform settings in the Item tab.
On this screenshot outlined Yellow you can see the same numbers we were just changing with shortcuts.

![image](https://user-images.githubusercontent.com/48511343/166726819-011758da-84e7-4eb7-b562-12f688514a6c.png)

So finally whats a Transform of an object? A Transform is a combination of object's location, rotation and scale. All 3 parameters together are called Transform.  
And how to change each of them you have just learned.

### Deleting, adding and duplicating objects

To Delete an object you need to select it and press **X**.  
A small window will pop up asking you to confirm your action and once you confirm the object will be deleted.  

![image](https://user-images.githubusercontent.com/48511343/166728982-f426751a-74fc-4486-9c02-28fb305478f5.png)

You can also delete with **Delete**.  

To create (in Blender we call it Adding) objects you press **Shift+A** (A for Add, Shift for... Remember its Shift).  
Once you do you will get a popup menu where you can choose what object you would like to add.  
It should look something like this:

![image](https://user-images.githubusercontent.com/48511343/166729463-2784629a-8df5-4294-92c6-7df3f4e99397.png)

Our cube is a mesh. And if you tried deleting it and now want it back you can find it in the mesh tab of the Add object menu (**Shift+A**, Mesh, Cube)
Here's a gif of me adding a cube:

![mjGv0Kbf13](https://user-images.githubusercontent.com/48511343/166729679-3df19438-ab51-4b2e-b9c9-46ae86225145.gif)


One last thing i want to teach is duplicating objects.  
To duplicate an object you select it and Press **Shift+D**.  

Which does 2 things:  
1. It first copy/pastes (Duplicates) your object exactly where it was, so you have 2 objects one inside another.  
2. And then itinstantly puts you in the Move mode.  

All with one shortcut. So now if you move your mouse the duplicate will move with it, like it would with our regular **G** shortcut. You can press **X**, **Y**, **Z**, **Shift+X**, **Shift+Y** and **Shift+Z** like usual too.  
Lets try duplicating our cube and moving it straight up on the Z right away.  
For that i select the cube and press **Shift+D then Z**.  
Here's what that looks like:

![Duplicating Gif](https://user-images.githubusercontent.com/48511343/166730421-8cf64a81-680d-450b-a508-f67164c0791d.gif)

This idea of a 2 in 1 command is important to understand because of how you cancel those commands.

Say you select a cube and press **Shift+D** because you want to duplicate it.  
But then you change your mind and press **Esc** to cancel.  
This only cancels the second part of the command, so the Move.
The Duplicate stays intact, because it was already finished before putting you into the Move. So if you just press **Esc** you will be left with 2 objects inside of eachother (this is called Doubling in 3d. Here we would have "Double objects" for example).
To cancel the Duplicate completely you need to press **Esc then Ctrl+Z**. Where **Esc** exits out of the Move, and **Ctrl+Z** (universal "Undo last action" shortcut) cancels the Duplicate.

So full "i wanna duplicate this... Wait no, i change my mind!" Situation goes like this:  

**Shift+D, Esc, Ctrl+Z**  

A bit annoying, i get it, but i didnt know that when i was starting out. Imagine how many doubling objects i had in my first projects.  
At least now you know this can happen.

### Homework 1. Snowman

So now your homework.  
Its a part of an education program for 1 on 1 mentoring im working on, your assignment is to do a model of a snowman.  
It should look something like this:  

![image](https://user-images.githubusercontent.com/48511343/166742944-ab8cae41-edfb-4080-a5bf-a9585802ffbc.png)

This thing (github) cant embed videos, but it has a player.  
So homework walkthroughs will be recorded and uploaded here, and will look like a bunch of links to videos for you to watch.  

I will try my best to not give you assignments where you have to do something that i have not explained yet.  
So i ofcourse, like any teacher, encourage you to try the homework for yourself first.  
The walkthroughs are only there to help you overcome any deadends that you may face while trying to do the assignment.  
Thats how you not fall into the "i can follow and understand tutorials, but whenever im doing something on my own i just cant do it" trap.  

You can even turn in your homework to me on Discord if you want to.  
Just send an image and a .blend file named "Homework 1. Snowman" or whatever the name and the number any further assignments will have.  
If i spot any mistakes i will tell you what they are and explain how you can fix them.  
Please send it in the #scooter-homework channel on my server though, not in DMs, because me noticing something in your work and explaining how to fix it could help someone else who might read our conversation! =)    

### (Walkthrough) Homework 1. Snowman:

Here are the videos:  

Part 1: https://user-images.githubusercontent.com/48511343/166741094-1ead9a66-41bc-48f9-90e2-f61ae6a3e04f.mp4  
Part 2: https://user-images.githubusercontent.com/48511343/166741623-6bd54e2d-ae2f-4314-a465-d94ed806581f.mp4  
Part 3: https://user-images.githubusercontent.com/48511343/166741805-c9000a22-c9b9-40e6-b36f-495fb6839c69.mp4  
Part 4: https://user-images.githubusercontent.com/48511343/166742341-ad3dd1cd-1031-4df2-9fb9-1107de42c83a.mp4  
Part 5: https://user-images.githubusercontent.com/48511343/166742560-c8bddfde-87d8-48ce-b66f-04874d00b55d.mp4  
Part 6: https://user-images.githubusercontent.com/48511343/166742807-5c9ffdde-2313-438f-ba0e-7d8b905ca6f4.mp4

## Editmode Basics

So we've reached editmode. This is where the "Modeling" part happens.  
In editmode you get in and actually manipulate the geometry of your object, making it into the shapes that you want.  


### Switching to Editmode

There are several ways to switch your mode to editmode.  
It is such a common tool that it has its own shortcut.  
To enter editmode you need to select an object you want to edit (lets select the cube for example) and press **Tab**.  
Here's what that should look like:  

![Editmode Tab Gif](https://user-images.githubusercontent.com/48511343/167247178-1deaae86-2609-4fcf-b2b3-6c5cdad1da27.gif)

Thats the way everybody uses to enter editmode.  
But there is also an entire dropdown full of modes in Blender.  
Here it is:  

![Modes Dropdown](https://user-images.githubusercontent.com/48511343/167247266-a1a11cc5-4786-485d-be1d-f02c99cd7314.png)  

### Geometry elements. Vertex, Edge, Face.

The cube is not the best object for visualizing some of the tools that will be shown here.  
So i will delete all of the objects i have and add a torus.  
It has way more geometry for us to experiment with.  

3D modeling uses alot of geometry terms.  
So the pieces of geometry are named like you would expect:

Vertices (i will most likely default to calling them "Verts", please keep that in mind):  
![Verts](https://user-images.githubusercontent.com/48511343/167247488-f15b1321-b51b-4675-95ea-a56f1c29912f.png)

Edges:  
![Edges](https://user-images.githubusercontent.com/48511343/167247536-2c66afea-30bc-4c92-b97f-ff98320df3ea.png)

Faces:  
![Faces](https://user-images.githubusercontent.com/48511343/167247553-9278440c-c662-406c-970c-dfbee823ddb2.png)

To switch what you want to select you can press one of these 3 buttons on the top left.
They are left to right:

*Vertex Select  
*Edge Select  
*Face Select  

![Selection modes (vert edge face)](https://user-images.githubusercontent.com/48511343/167247655-1725402c-f3f5-431f-a9ee-ebcf23248003.png)

You can enable multiple of those modes at the same time by Shift clicking them, but lets not do that to not get confused.  
You can also press **1**, **2** or **3** on your keyboard (Not on the numpad, but on the number row) to switch between Vertselect, Edgeselect and Faceselect.  
Thats what im used to and i recommend getting used to.  

### Editmode Operations

In editmode we can do all the things we have learned about for object mode.  
Like moving, rotating, scaling, duplicating, deleting, adding.  
Except we will be doing that with pieces of geometry, and not entire objects, like we used to in object mode.
Though notice that you can not really rotate or scale a vertex, because its supposed to only represent the position in 3D space, so it doesnt have any scale or rotation.  
Same selection rules work too. **Leftclick** to select, **Shift+Leftclick** to add to the existing selection.  

Now lets figure out what new things we can do in Editmode.  
Lets start with selection options that we get.  

First of all, in both editmode and objectmode, you can press **A** to select all, and **Alt+A** to deselect all.  
You will see me using that alot, so i had to explain how im doing it.  

You can select the entire loop of vertices, edges and or faces with **Alt+select** (when i say "select" i mean leftclick. its that some people use rightclick to select, so im generalizing it to "select")  
Here's what that looks like for Vertices, Edges and Faces:  

![Loop Select](https://user-images.githubusercontent.com/48511343/167248655-f0f3a6f4-91a7-418b-8625-ace54d8bb960.gif)

This is called Loop Selection.  
If it seems weird and unpredictable which way it will select, its because where you click matters.  
Think of it like this:  

![Loopselect direction visualisation](https://user-images.githubusercontent.com/48511343/167248850-a7085dcd-b057-44b4-b0bf-a41a937042f1.png)

Imagine that the face outlined blue has these regions. And depending on what region you click, the direction of the Loopselect will change.  
Left and Right regions will result in a Horizontal loop, and Top and Bottom regions will result in a Vertical loop.  

When Loopselecting edges its pretty clear how the selection will go.
The direction is chosen according to the direction of the edge.  
(Horizontal edge = horizontal direction, Vertical edge = vertical direction)

And when Loopselecting vertices it is the rule as loopselecting edges.  Just click the edges even though you're in vertselect mode.  

Another way to select is Pick shortest path selection.  
If you select a piece of geometry, then **Ctrl+select** some other piece of geometry, blender will select all the geometry between the two pieces that you have selected. 
It will do that in using the shortest path from piece one to piece two.   
Here's what that selection option looks like:  

![Pick shortest path GIF](https://user-images.githubusercontent.com/48511343/168119306-e8c2804e-ac15-4658-904e-c57e44995baf.gif)

Another way to select is selecting a rectangular area on a grid of faces (polygons).
To do that select a piece of geometry (usually a face) that should represent the first corner, and **Ctrl+Shift+select** the diagonally oposite corner to the one you have selected first.  
That will select a rectangular area inside the two corners you've specified.  
This is very rarely shown in tutorials, but i use it alot, and i know i will just use it somewhere and forget to explain how i did it, so im explaining it to you now.  
In reality this is also the shortest path selection, except with the "Fill area" checkbox enabled.  
It just happens to have a dedicated shortcut.  
Here's what that selection method looks like:  


![Rectangle Select](https://user-images.githubusercontent.com/48511343/168120929-d9a8b735-939c-4e1d-be56-c3078dc6ad9a.gif)


Now that we know how to select the geometry we want lets figure out what we can do with out selections.  

First thing is Extruding.  
Remember how Duplicating is a 2 in 1 operation? So it extruding, and it should be canceled in the same way.  
To extrude some geometry just select whatever geometry you want to extrude and press **E**, and then move your mouse to move the extrusion.  
Leftclick to confirm the movement like usual.  
I think verbally explaining what extrude is supposed to do will just cause confusion, so here's a GIF of what extrude does:  
No need to overthink it.  

![Extrude GIF](https://user-images.githubusercontent.com/48511343/168122953-ec206355-5339-486b-884f-ad2765a090e5.gif)

Another common operation is Insetting.  
What it does is it offsets the edges of whatever faces you're insetting to the inside an equal distance.  
To do an inset select faces you want to inset and press **I**.  
If you want to inset individual faces of the selected region, like a rectangle selection for example, just press **I** a second time.  
That toggles "Inset individual" on and off.  
Here's what insetting looks like:  

![Inset GIF](https://user-images.githubusercontent.com/48511343/168123985-5efac850-c7d0-4f0d-8c67-7c86b02956f2.gif)

Then there's beveling.  
In Blender this is a universal name for both a fillet and a chamfer.  
To do a bevel you need to press **Ctrl+B**.
It will work on edges or faces, but if you want to bevel vertices you need to press **Ctrl+Shift+B**.  
By default you have a single segment bevel, which is essentially a chamfer.  
If you want a fillet then after you press the shortcut for beveling you just **Scroll the Mousewheel Up** to increase the amount of segments. That will give you a rounded (filleted) edge.  
Here's what beveling looks like:

![Beveling GIF](https://user-images.githubusercontent.com/48511343/168124941-80f31fc4-d0ba-46ea-bf85-2013de1f5f33.gif)

You can also delete any piece of geometry you want with **X**.\
And now unlike objectmode you will get some choices, and not just a "please confirm" popup.

[Screenshot delete menu]

For now we just want 2 of those.\
"Vertices" and "Faces".\
Ofcourse feel free to explore the rest of them, but i will be explaining them as we need them.\
Here's what deleting looks like:\

![Deleting Gif](https://user-images.githubusercontent.com/48511343/168315849-cd59a723-531d-48ae-b1cd-6a378875b39b.gif)

Now that we have deleted some faces lets fill them back in.\
Select 4 (or however many you want to be filled in with a face) vertices and press **F**.\


![4 vert fill with face Gif](https://user-images.githubusercontent.com/48511343/168316085-01c39fc7-17e3-4199-b980-b89d2dea62f2.gif)


You can also select 2 vertices (or an edge, its technically the same thing) and press **F** repeatedly with (important) your over the general direction where you want the faces to be created.\
This feature is pretty reliable, i wouldnt call it a gimmick, i use it all te time.\
Here's what that looks like:\

![Smart filling with F GIF](https://user-images.githubusercontent.com/48511343/168316454-9da89f0b-b3d7-4345-94e2-4021049d6ce4.gif)

This functionality is polished and finalized in the F2 addon (I show how to enable it after showing what it can do).\
It can do 2 things that Blender by default (vanilla Blender) can not:\
1. It can start filling faces with no initial direction.\
in vanilla if you want to fill to the right, there has to be a face on the left, or blender wont understand which direction to fill in.\
F2 Addon understands, its gonna fill in the direction of your mouse cursor.\
2. It can create a face when just one vertex is selected.\
This one vanilla just can not do at all.\
In the demonstration of this one i press **F** and that creates a face, it also allows me to right away move the vertex oposite to the one that was initially selected.\
In the demonstration i just cancel that movement with **Rightclick**, to keep that vertex in place.\

Here are the demonstrations:\

![F2 fill direction Gif](https://user-images.githubusercontent.com/48511343/168317613-fef92e27-d31b-4a1e-a4dd-b685d18a7749.gif)
![F2 single vert selection face Gif](https://user-images.githubusercontent.com/48511343/168318096-e57d7f53-96df-41ff-8b8a-7023e6fd545e.gif)


**HOW TO ENABLE F2**\
**GRIDFILL**\
**fill,loopcut,join to go** \
** NOTE TO SELF: start this section with modeswitching, All demos on a torus! F2 ADDON!!!! Extrude inset bevel delete fill loopcut join**