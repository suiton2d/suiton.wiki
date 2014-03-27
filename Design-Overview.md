In the current market, there doesn’t exist a very wide selection of 2D game engines and those that do exist, either target one platform or require a lot of capital to get started. There are some 3D Game Engines, such as the Unity engine, that can be modified to develop 2D games, however the interfaces become clunky at best and the workflow is still not fantastic. N2D aims to remedy these problems.


### Technology Used
N2D is built on top of libgdx, a high-level, cross-platform game development library written in Java. The use of libgdx allows us to not worry about the low level implementation of things such as rendering, sound playback, input management, etc… and instead focus on building the engine itself. Users will use a WYSIWYG interface written in java for creating their game worlds and managing their assets. The use of the java programming language means that we only need to maintain one code base and can deploy to all three of the target operating systems (PC, Mac, Linux). To create their games logic, developers can use the javascript language. 

Various SDKs, such as the Android SDK and the OUYA ODK will also be used for their respective platform specific features.1