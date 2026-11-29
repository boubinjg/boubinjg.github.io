
Metadata

title
    Research
permalink
    /research/
author_profile
    true

My research sits at the intersection of autonomous systems, machine learning, and computer systems. I develop the algorithms and systems that allow autonomous platforms to perceive, reason, and act in complex real-world environments—especially when computation, energy, communication, and time are limited.

A central question motivates this work: How can we move increasingly capable intelligence out of the cloud and into the autonomous systems operating in the physical world? My group explores this question through aerial robotics, edge computing, real-time sensing, and applications in agriculture, environmental monitoring, search and rescue, and humanitarian demining.
Research areas
Autonomous systems and aerial robotics

Autonomous aerial systems must do more than follow a planned path. They must make decisions in changing environments, coordinate with other agents, and adapt to limited onboard resources and imperfect communications. My work explores the software, algorithms, and system architectures that make these capabilities practical, including autonomous UAVs, multi-agent coordination, network-aware planning, and heterogeneous aerial and ground systems.
Edge intelligence and resource-constrained computing

Autonomous platforms often operate far from reliable infrastructure and cannot depend on continuous access to remote computing resources. I study how to deploy and manage machine learning and other computational workloads on resource-constrained platforms. This includes efficient inference, edge resource management, real-time processing, and systems that adapt to changing computational and communication conditions.
Hyperspectral sensing and real-time remote sensing

Hyperspectral sensors capture information across many narrow wavelength bands, revealing material and environmental characteristics that conventional cameras may not distinguish. My group develops methods and systems for processing these data in real time, directly onboard small autonomous platforms. This work includes spectral analysis, band selection, anomaly detection, and machine-learning pipelines designed for field deployment.
Applications in the physical world

These systems are motivated by challenging problems where better sensing and autonomy can make a practical difference. Current and recent application areas include precision agriculture, invasive-species and environmental monitoring, wilderness search and rescue, and humanitarian demining. These applications provide demanding settings in which to evaluate autonomous systems under real operational constraints.
Featured projects
REMIX — Real-time hyperspectral processing

REMIX is a real-time hyperspectral processing pipeline designed for small unmanned aerial systems. It brings computationally intensive image-processing and anomaly-detection capabilities onboard the aircraft, enabling analysis close to where data are collected rather than relying on a remote processing station.

The project supports research on real-time edge processing and applications including environmental sensing, search and rescue, and landmine detection. REMIX is also a foundation for technology translation through Iridis, the company I founded to develop real-time hyperspectral sensing and processing technologies for autonomous platforms.
SpectraMine — Aerial hyperspectral landmine detection

SpectraMine investigates the use of hyperspectral imaging and onboard processing for aerial landmine detection. The goal is to combine spectral information with real-time computation on small UAVs to support detection in environments where conventional sensing approaches can be challenging.

This work brings together hyperspectral sensing, anomaly detection, machine learning, and resource-constrained edge computing. The project was represented in work accepted to the 2026 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS).
Autonomous systems for agriculture

Agricultural environments provide a demanding setting for autonomous systems: platforms must navigate large and sometimes cluttered fields, collect useful observations, and make decisions with limited time and computing resources. My earlier and ongoing work in this area includes autonomous aerial scouting, UAV swarms, edge-based machine learning, and crop-condition monitoring.
UAV swarms and network-aware autonomy

Multi-UAV systems introduce challenges in coordination, communication, and distributing work across heterogeneous platforms. My research in this area explores multi-agent autonomy, resource-aware deployment, and network-aware path planning, including how communication constraints affect the decisions made by autonomous teams.
On-drone sensing for search and rescue

In wilderness search and rescue, autonomous platforms may need to process large volumes of sensor data in remote environments with limited connectivity. Our work investigates real-time hyperspectral anomaly detection onboard UAVs as a way to help identify areas of interest while reducing dependence on offboard processing.
Recent research highlights

I use this section to share selected publications, project milestones, field demonstrations, and student accomplishments. New items can be added to _data/research_news.yml; the list below is generated automatically from that file.

{% if site.data.research_news and site.data.research_news.size > 0 %}
{% for item in site.data.research_news %}
{{ item.title }}

<small>{{ item.date }}{% if item.category %} · {{ item.category }}{% endif %}</small>

{{ item.summary }}

{% if item.url %}[Read more]({{ item.url }}){% endif %}

{% endfor %}
{% else %}
Research updates will appear here as new items are added.
{% endif %}
Selected publications

For a complete and current list of journal articles, conference papers, and other publications, please see my
publications page or Google Scholar.

I am always interested in collaborations that bring together autonomous systems, sensing, machine learning, and computer systems to address challenging problems in the physical world. Please feel free to get in touch.

