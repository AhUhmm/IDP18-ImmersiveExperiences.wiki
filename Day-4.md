The plan for Thursday morning was clear - debugging the script and finalise the concept of code. We already knew that we will use Unity to create scenes > ArKit to create AR environment > XCode to compile apps on mobile devices > Spacebrew.cc to communicate between devices and create the shared AR experience.

**Our biggest questions we were trying to solve today:**

1. [Event listeners in Unity](https://forum.unity.com/threads/how-to-addlistener-featuring-an-argument.266934/)

2. [TEST](https://forum.unity.com/threads/how-to-addlistener-featuring-an-argument.266934/)

3. [TEST](https://forum.unity.com/threads/how-to-addlistener-featuring-an-argument.266934/)

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/popcourse.gif)

**Short description of how everything will work:**

The prototype for Friday will be a shared AR scene where people will be able to draw in a 3D space by using a particle system and see live what others are drawing in the same physical space. The AR scene will be created in Unity using [ARKitPlugin](https://bitbucket.org/Unity-Technologies/unity-arkit-plugin). In order to share the scene within a group of several devices, we will use [Spacebrew](www.spacebrew.cc). By using those tools we will be able to share the position(x,y,z) and colour(rgba) of recently created particles and see it with other devices. 

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Day_04_04.jpg)

**A description of how the code works:**

Spacebrew Events and Particle painter

After compiling everything to Xcode we used a JavaScript multiple string subscriber ([get the code](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/Spacebrew-js-MultipleStringSubsbcriber)) for Spacebrew to log values we are sending. 

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Day_04.gif)

**Our further steps:**
* Test it with people in a natural environment (design questions, interactions)
* Try to load the local Spacebrew server using Raspberry PI
* GUI > improve button element
* UI > I/O HSV Colour picker + Touchevent to draw
* Occlusion 
* World Map
* Lifetime of a particle system
* Speed of drawing = pressure (size of a particle system)
* Further concept