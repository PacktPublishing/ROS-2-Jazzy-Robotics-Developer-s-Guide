<h1 align="center">
ROS 2 Jazzy Robotics Developer's Guide, First Edition</h1>
<p align="center">This is the code repository for <a href ="https://www.packtpub.com/en-us/product/ros-2-jazzy-robotics-developers-guide-first-edition-9781808810619"> ROS 2 Jazzy Robotics Developer's Guide, First Edition</a>, published by Packt.
</p>

<h2 align="center">
Build, simulate, and debug robotics applications with Python, Gazebo, and Nav2
</h2>
<p align="center">
Mohit Tripathi</p>

<p align="center">
  &#8287;&#8287;&#8287;&#8287;&#8287;
   <a href="https://www.amazon.com/ROS-Jazzy-Robotics-Developers-Guide/dp/1808810619?crid=1E4L5JNIOBR12&dib=eyJ2IjoiMSJ9.VIyxN13iZHV9tP7-8PRdtw.5f3YLsjq-mcJghWZuVJeUjPXN50d-XovJ2cxq-r7k5E&dib_tag=se&keywords=9781808810619&qid=1796022900&sprefix=9781808810619%2Caps%2C349&sr=8-1"><img width="32px" alt="Amazon" title="Get your copy" src="https://cdn-icons-png.flaticon.com/512/15466/15466027.png"/></a>
  &#8287;&#8287;&#8287;&#8287;&#8287;
</p>
<details open> 
  <summary><h2>About the book</summary>
<a href="https://www.packtpub.com/en-us/product/ros-2-jazzy-robotics-developers-guide-first-edition/9781808810619">
<img src="https://content.packt.com/B42512/cover_image_small.jpg" alt="ROS 2 Jazzy Robotics Developer's Guide, First Edition" height="256px" align="right">
</a>

Build reliable robotics applications by learning how to connect nodes, sensors, and control systems. This practical guide takes you from your first Python node to multi-node ROS 2 Jazzy applications through guided examples, simulation, and a hands-on autonomous conveyor monitoring project.
Start by setting up ROS 2 workspaces and packages, then implement topics, services, actions, and launch files. Learn how executors, callback groups, QoS, and lifecycle nodes affect runtime behavior. Apply these skills to build a configurable conveyor monitoring system with custom interfaces and service-based mode switching.
Next, model robots with URDF and Xacro, visualize TF2 frames in RViz2, and connect Gazebo simulation to ROS 2. Build maps with SLAM, configure localization and Nav2 navigation, explore motion planning with MoveIt 2, and implement perception pipelines using OpenCV and YOLO.
By the end of this book, you'll be able to bring together communication, simulation, navigation, and perception workflows to develop and troubleshoot your own ROS 2 robotics projects.</details>
<details open> 
  <summary><h2>Key Learnings</summary>
<ul>

<li>Create Python nodes with topics, services, actions, and interfaces</li>

<li>Configure ROS 2 systems with launch files, YAML, and namespaces</li>

<li>Manage ROS 2 runtime behavior with QoS and lifecycle nodes</li>

<li>Model robots with URDF and Xacro and visualize TF2 frames in RViz2</li>

<li>Connect simulated LiDAR and camera data using Gazebo and ROS-GZ</li>

<li>Build maps with SLAM and configure robot navigation with Nav2</li>

<li>Explore robot arm kinematics and motion planning with MoveIt 2</li>

<li>Implement object detection using OpenCV and YOLO</li>

</ul>

  </details>

<details open> 
  <summary><h2>Chapters</summary>
     <img src="https://cliply.co/wp-content/uploads/2020/02/372002150_DOCUMENTS_400px.gif" alt="ROS 2 Jazzy Robotics Developer's Guide, First Edition" height="556px" align="right">
<ol>

  <li>Set Up ROS 2</li>

  <li>Build ROS 2 Nodes</li>

  <li>Configure ROS 2 Systems</li>

  <li>Engineer the ROS 2 Runtime</li>

  <li>Build a Conveyor Monitor</li>

  <li>Model and Simulate a Robot</li>

  <li>Connect Sensors and Motion</li>

  <li>Map, Localize, and Navigate</li>

  <li>Plan Robot Manipulation</li>

  <li>Build a Perception System</li>

</ol>

</details>


<details open>
<summary><strong>Requirements for this book</strong></summary>

To get the most out of this book:

- Use a native Ubuntu 24.04 LTS installation with ROS 2 Jazzy for the book's commands. *Chapter 1* takes you through installation and the first workspace build. Have a terminal, a text editor, and a machine that can run Gazebo and RViz2. The simulation, navigation, manipulation, and perception chapters call out their additional dependencies as needed.

- Use the code version and launch file named in each exercise. Build the workspace when instructed and source the intended workspace in each new terminal. Follow the separate Python environment setup in the perception chapter so the vision packages can be installed without disturbing the ROS 2 setup.

If you're new to ROS 2, work through *Chapters 1–5* in order. Start the simulation exercises at *Chapter 6* if you're already comfortable writing and configuring nodes. Work through *Chapters 6 and 7* before the navigation exercise, since mapping and localization depend on the robot model, sensor data, and odometry introduced there.

At the end of an exercise, verify one concrete result: a message on the expected topic, a connected transform, a usable map, or a completed motion plan. If the result differs, note the launch command, topic name, and what you observed. Check the message type, frame, and simulation clock before tuning a parameter. Change one thing and run the same check again.

</details>
    


<details> 
  <summary><h2>Get to know Authors</h2></summary>

 Mohit Tripathi is an engineer and educator who helps learners turn ROS 2 concepts into working robotic systems. He brings over nine years of real-world experience in embedded systems and IoT, including roles at Maersk and Panasonic. His work spans embedded Linux, edge-to-cloud systems, computer vision, and robotics software. He created the Udemy course “ROS 2 Jazzy: Complete Robotics Developer Course,” guiding learners from fundamentals to hands-on projects. His teaching connects simulation, sensors, navigation, and perception through practical examples. He focuses on explaining not only how to run code, but why it works, how to diagnose failures, and how individual components come together to build complete, reliable robotics applications.



</details>
<details> 
  <summary><h2>Other Related Books</h2></summary>
<ul>

  <li><a href="https://www.packtpub.com/en-us/product/ros-2-from-scratch-first-edition-9781835881408">ROS 2 from Scratch, First Edition</a></li>

  <li><a href="https://www.packtpub.com/en-us/product/mastering-ros-2-for-robotics-programming-fourth-edition-9781836209010">Mastering ROS 2 for Robotics Programming, Fourth Edition</a></li>
 
</ul>

</details>
