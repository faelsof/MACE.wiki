# M.A.C.E. : Military Applications of Cyber Effects
## Abstract
Warfare environments, particularly those for Special Operations Forces (SOF), are becoming increasingly densely populated, both in the physical and cyber domains. This environment requires a re-examination in capabilities typically provided by national support elements such as satellite, including the ways in which our warfighters navigate, communicate, and engage. By leveraging new and existing technologies already embedded in an environment and applying machine learning (ML) and artificial intelligence (AI), we can improve the speed and efficiency with which our warfighters assess threats, map areas, communicate, and conduct operations. Project MACE seeks to investigate and apply the Military Applications of Cyber Effects in ultra-dense urban environments through object recognition and identification across the physical, cyber, and electromagnetic (EM) domains. At time of writing, the Project has neared completion of Phase 1 with a locally configured database and two of three detection systems (network and RF) operational. Phase 2 of the Project will progress into the application of ML and AI and begin conducting feasibility tests for proof of concept. Phase 3 will involve the deployment of capabilities in a simulated “smart favela.”

### Authors
Crystal LeFebvre, Stephanie Whisman, Victor Dane Smith, Ramsey Elbasheer, Saitarun Irigala, David Salvador, and Pablo Breuer
### Keywords
Military applications, cybersecurity, cyber effects, Internet of Things, Internet of Battle Things, machine learning, artificial intelligence
### Reference Format
LeFebvre, C., Whisman, S., Smith, V. D., Elbasheer, R., Irigala, S., Salvador, D., & Breuer, P. (2019) M.A.C.E. : Military applications of cyber effects, GitHub Wiki. 
### Last Updated 04.18.2019

## Table of Contents

[Introduction](#intro)

[Problem Statement](#probs)

[Proposed Solution](#solu)

[Phases of the Project](#phases)
> [Reconnaissance & Discovery](#p1)
>
> [Ingestion](#p2)
>
> [Capabilities](#p3)

[Current Status of the Project](#status)

[Efforts Moving Forward](#efforts)

[References](#ref)

[Acknowledgements](#ack)

[Further Reading](#further)


## <a name="intro"></a>INTRODUCTION
aaa

## <a name="probs"></a>PROBLEM STATEMENT
SOF warfighters will operate in increasingly technical and densely populated urban areas in which 1) satellites and other space-based assets will be unable to reliably collect information from the ground level, 2) satellite communications will be unsuitable due to an inability to see the horizon without compromising operator safety, 3) the EM environment will pose significant challenge to traditional ground-based RF communications, and 4) traditional air-based munitions will result in an unacceptable collateral damage estimate and the proportion of enemy::neutral::friendly operators will require an increased level of precision and discretion during engagements. Additionally, second and third world countries will adapt to IoT technology faster than the U.S. due to an absence of legacy infrastructure. This environment requires a re-examination in capabilities typically provided by national support elements such as satellite, including the ways in which our warfighters navigate, communicate, and engage.

## <a name="solu"></a>PROPOSED SOLUTION
In order to maintain the integrity of covert operations in ultra-dense urban environments, and to allow operators to move, communicate, and engage effectively, it will be necessary to introduce minimal outside technology and instead to leverage existing technologies in the environment. Additionally, operators will need to quickly assess and map these technologies and their capabilities.

We (the team at SOFWERX and our guiding officer Pablo Breuer) posit that the use of multiple simultaneous device signatures from RF, network, and visual mediums will be more accurate for device identification, and furthermore can and should be combined with machine learning and artificial intelligence to improve efficiency and reduce the cognitive load of operators. Using open source technology, we aim to create a small, drone-mountable device which can unobtrusively collect device signatures from the surrounding environment across the physical (digital image), electromagnetic (RF signal), and cyber (network information) domains, and then return this information to an artificial intelligence system capable of identifying device meta data from one or more given signatures. This knowledge can then be used to securely map an area, identify potential threats, and provide the data necessary to grant operators access to these existing systems. 


## <a name="phases"></a>PHASES OF THE PROJECT
The collective effort to explore the ways in which existing technology can be leveraged to better enable SOF operators and other warfighters has been referred to as M.A.C.E.: Military Applications of Cyber Effects. 

### <a name="p1"></a> Reconnaissance & Discovery
Phase 1 of MACE seeks to establish a device signature repository spanning the physical, EM, and cyber domains, and merge that signature repository with artificial intelligence to uniquely identify devices and their embedded capabilities in the physical, EM, and cyber domains.

### <a name="p2"></a> Ingestion
The second phase of MACE will require a device or program that quickly assess, maps, and integrates knowledge gained from Phase 1 in order to provide offensive, defensive, and support capabilities based on physical, EM, and cyber domains.

### <a name="p3"></a> Capabilities
Phase 3 of MACE aims to conduct operations in ultra-dense urban environments while taking advantage of embedded capabilities and opportunities already present. Feasibility testing will involve the creation of a “smart favela” in which we can test deployment and accuracy of capabilities across the cyber, physical, and EM domains.


## <a name="status"></a> Current Status of the Project [Updated 4.18.2019]
As of time of writing, MACE is nearing the completion of its first phase, with a locally configured database suitable for merging with Kibana Elastic Search that has been populated with test metadata from BestBuy’s API catalog of drones, cameras, and smartphones. Network information was successfully collected over the course of five days, allowing identification of devices by MAC address, longitude, latitude, altitude, and other cyber data, and all collected data has been parsed into XML formatting for storage in the database. We were successfully able to touch and read the RF environment of Wi-Fi and BlueTooth communications protocols, though a system upgrade made the scripts incompatible with the GNURadio program; documentation for the reconstruction of the original scripts can be found on the associated GitWiki. Due to difficulties with Tensorflow integration and quality of training data, the visual team did not perform as expected, and this portion of the Project has regressed.

## <a name="forward"></a> EFFORTS MOVING FORWARD
The Summer 2019 cohort of SOFWERX interns is scheduled to work on MACE until further notice. They are poised to enter Phase 2 of MACE for Ingestion, and will be focused on integrating data and systems from all previous teams, as well as designing a machine learning algorithm and associated AI to analyze and learn from the data previously connected. The team will need to either build a single system or find a means of aggregating existing data collection systems into a single device that is capable of fitting on a drone or other small UAV for environment scanning and mapping. Effort should be taken to make this new system network and device agnostic so that it can be run on multiple operating systems and function with little to no support from existing national assets such as GPS. The Summer 2019 cohort should be able to perform feasibility tests and vulnerability testing on the device, with a successful flight demo capable of identifying a minimum of three devices by August 2019.

## <a name ="ref"></a> REFERENCES

## <a name="ack"></a> ACKNOWLEDGEMENTS
The intern effort at SOFWERX is funded through Cyber Florida.

## <a name="further"></a> FURTHER READING
LeFebvre, C., Whisman, S., Smith, V. D., Elbasheer, R., Irigala, S., Salvador, D., & Breuer, P. (2019, April). M.A.C.E.: Military Applications of Cyber Effects. Poster session presented at the Cyber Florida 2019 Research Symposium, Tampa, FL. 

LeFebvre, C. (2019). Cyber synergy:  Preliminary efforts in the military applications of cyber effects (MACE) in ultra-dense urban environments. [Internal document]
