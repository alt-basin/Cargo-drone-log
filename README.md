# Cargo-drone-log
  ### PROJECT OVERVIEW:

  **Main description**

  - The goal of this project is to develop a prototype autonomous cargo drone capable of lifting payloads of up to 3 kg while operating with minimal human intervention. The system is designed to perform tasks autonomously and only require human assistance for maintenance or charging.

- To achieve this, the drone will be equipped with an automated landing and charging system. Upon reaching a designated charging area, the drone will be capable of landing safely, folding its arms, and connecting to a charging station without manual assistance.

- For indoor operation, the drone will utilize a ceiling-mounted ESP32-S3-WROOM-N16R8-1 with an attached camera module to monitor and estimate the drone's position within the operating environment. This external vision system will provide positional data when GPS signals are unavailable or unreliable indoors.

- The primary objective of this project is to demonstrate the application of robotics and autonomous systems in labor-intensive tasks. By carrying loads and executing assigned missions autonomously, the drone aims to reduce physical workload, improve operational efficiency, and showcase the potential of autonomous aerial systems for future industrial and logistics applications.

**Project Motivation**

The initial motivation for this project was to develop a competitive entry for the National Robothon 2027. While researching existing drone designs and seeking inspiration, I came across a video showcasing a drone constructed from wood that featured a self-folding mechanism. This particular feature captured my interest, as it demonstrated a potential solution for improving portability and storage efficiency.

The concept led me to explore whether a self-folding system could provide a practical mechanical advantage for a cargo drone, particularly in terms of space management, transportation, and automated docking. As a result, the folding mechanism became one of the key design features considered for this project.

To begin development, priority was given to the drone's core systems, including the flight controller and electronic speed controllers (ESCs), propulsion system (motors), and power system (battery). These components form the foundation of the aircraft and largely determine its flight performance, payload capacity, reliability, and overall feasibility. Establishing these fundamental systems first provides a stable platform upon which additional features, such as autonomous navigation, indoor positioning, and automated folding mechanisms, can later be integrated and tested.
