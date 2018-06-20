# Day 1

* Desk research and personal inspiration
* Share references among us and talked about possible tools. We almost made the mistake of focusing on which tool to use, before having a clear idea, then moved back. 
* Walk out: reflection on how AR would fit. We almost body stormed to imagine how we would use different AR interfaces (e.g.: AR advertisements) in the environment close to us. 
* Compile mood boards: we compiled 2, the first one focused on what is the model of augmented content that Google and artists are promoting and imagining, and another one with references to tools that allow modifying public places on a small scale. At this stage we were considering the idea of building a framework to experience what a public space fully packed with AR content would look like, and how we could interact with such space, but the first feedback actually pushed us in another direction: first try to figure out why someone would use AR in a public place. 

**Links of the day:**

[HotNinja Wifi Messages](https://blog.arduino.cc/2018/05/07/hot-ninja-messages-other-devices-using-wifi-ssids/)

[AR Web / Google](https://www.blog.google/products/google-vr/augmented-reality-web-everyone/)

[Why Web AR is a future](https://medium.com/arjs/why-web-apps-are-the-future-of-augmented-reality-c503e796a0c5)

[AR Experiments w Google](https://experiments.withgoogle.com/collection/ar)

///

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/mood_2.png)

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/mood_1.png)

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/ALL.jpg)

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Brainstorm_01.jpg)

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Brainstorm_02.jpg)

# Day 2

* We started the day with a short debrief about yesterday and which direction should we pick. We all agreed to explore COMMUNITY AR direction more and had 15 minutes timeboxed brainstorm to come up with as many ideas around the direction as possible. 
* Went out for a team walk and discussed the outcome of the brainstorm there. During the sharing session tried to stretch ideas more by asking questions "and then..". 
* We also agreed on possible assumptions which couldn't be researched at the moment like in the possible future scenario we will have: a) the unified protocol to provide/access the AR content from every device. b) physical surfaces will be proprietary AR real estate. c) AR content will be experienced constantly.

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Day_02_Assumptions.png)

* We came up with three concepts that should be presented during the feedback session, we tried to raise different design questions with every concept. We also thought about that the current state of AR is that we have content providers and content consumers and somehow we would like to merge those two into one and give more agency for users in this field.

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Day_02_Scenarios.png)

* All concepts are under the umbrella of question **How might we enable people to start generating content in a physical/virtual space?**
1. INTRUSIVE AR
In a future filled with AR content in public places, how would AR vandalism and AR spam look like? The concept explores emerging activities like how to interfere in the constant stream of virtual objects curated and provided by future infrastructure owners and companies. We also took a step further in a fiction and raised the question of what kind of possible future jobs like AR environment cleaners could appear.

2. INFORMATION LAYERS 
One of the ways how to enable people to start contributing is on top of the public virtual view add private channels where people could share objects with one each other and overlay with them the layer of public information. The example we provided was a courtyard of the Institute where you can see the publicly available content there and also contribute and add content to different private channels.

3. AWARENESS OF VIRTUAL OBJECTS IN PHYSICAL SPACE
Nowadays the augmented reality is relying on another layer that people can experience it mostly through sight and to do that they need a screen in between. So what if we enhance the interaction between the physical world and the virtual one, making the objects from the two worlds aware of the presence of each other. And then what if people can experience the virtual world through other senses like haptic?

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Day_02_ALL.png)

# Day 3

**Links of the day:**

UNITY / AR KIT / AR KIT 2:

[Building your Unity game to an iOS device for testing](https://unity3d.com/learn/tutorials/topics/mobile-touch/building-your-unity-game-ios-device-testing)

[What’s new in Unity ARKit Plugin for ARKit 2 - Unity Blog](https://blogs.unity3d.com/2018/06/14/whats-new-in-unity-arkit-plugin-for-arkit-2/)

[ARWorldMap Shareable World](https://developer.apple.com/documentation/arkit/arworldmap?language=objc)

[Ar Shared Experience](https://github.com/Unity-Technologies/SharedSpheres)

[Unity releases a plugin to try AR KIT 2](https://mobile-ar.reality.news/news/unity-gives-developers-keys-arkit-2-0-capabilities-via-updated-plugin-0185285/)

Shared Experience:

[USDZ Universal format for AR](https://www.pcmag.com/news/361574/usdz-apples-new-file-format-for-augmented-reality-explaine)

[USDZ Universal format for AR](https://arcritic.com/2089/usdz-file-format/)

[User-generated AR content / Snapchat / Lens Studio](https://lensstudio.snapchat.com/)

[Facebook Motion capture AR Costumes](https://next.reality.news/news/forget-face-masks-facebook-is-working-full-body-ar-camera-effects-0182404/)

[Reference project Reddit Place](http://sudoscript.com/reddit-place/)

* The main task in the morning was to come up with one set up what we are going to build and test on Friday. The thing what we could be done better was to keep in mind the end thing what are we building while thinking about the feasibility. We had a clear direction that we will work with shared experiences and explore that field and have few possibilities for setups:
1. A dedicated virtual space for people for sharing the content. The main inspiration comes from a [sculpture in Rome](https://en.wikipedia.org/wiki/Pasquino) and probably this set up will be used during the final demo of the workshop.
2. Simple drawing in the space and sharing the experience with others. (requires AR KIT 2 or another idea how to share the same scene in two different devices)
3. Leaving a drawing in a particular space and find it by someone else (requires using AR KIT 2 and persistent tracking)
4. AR meet up where every person wears an augmented costume (just for fun but turns out [Facebook is about to do it](https://next.reality.news/news/forget-face-masks-facebook-is-working-full-body-ar-camera-effects-0182404/))
![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Morning%20Setups.jpg)

* In order to decide which set up we should build and test until Friday demo we divided into groups and did a desk research about the feasibility by checking resources about Unity, AR Kit, Ar Kit 2, a plugin released by Unity to test AR Kit 2 functionalities and to get more insights on experience itself by looking what kind of shared experience AR projects are already there and what are approaches of companies that have projects in this field. We identified few types of objects used in shared experience AR scenarios: 3D objects, Merged 3D and 2D objects (Snapchat Lens studio is using GIPHY API to place 2D GIFs into 3D scenes and the outcome is pretty interesting), dialog boxes that could be accessed through different media.
* After the research, we went out for a team walk to test a running example of Unity Scene that allows us to draw with a particle system in 3D space.

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/SpaceDrawings.gif)

While trying the technology we saw potential in several aspects of possible future interactions and decided to go on with shared drawing experience.

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Setup%20for%20FRIDAY.jpg)

* In the studio we defined 3 steps to check the feasibility of the future set up by dividing the work into 3 parts: 
1. A shared scene, how can we achieve that two devices would share the same scene and see all manipulations live?
2. A persistent scene, figure out do we need to use a physical object detection for anchoring the scene?
3. What is inside a Unity drawing script, how can we manipulate the brush?
* By the end of the day we have 3 build options:
1. Build the scene using AR KIT 2 (lacks of resources, examples and documentation online)
2. Build the scene using Unity plugin for AR Kit and send position variables via SPACEBREW
3. Build the scene using ARCore (The communication between devices isn't live)

![](https://github.com/AhUhmm/IDP18-ImmersiveExperiences/blob/master/img/Setup%20for%20FRIDAY.jpg)