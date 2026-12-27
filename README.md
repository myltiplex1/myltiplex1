# Hi, I'm Enoch Soyinka

**[Visit my website](https://enoch-soyinka.vercel.app)** to see photos and videos of my projects and try the interactive demos.

I am a First Class graduate of Electronic and Electrical Engineering from Obafemi Awolowo University, Nigeria, where I specialized in Control and Instrumentation. I work across electronics, embedded systems, machine learning and control, and I most enjoy projects that bring several of them together.

I develop low-cost embedded systems that acquire and process physiological signals, including biopotentials (ECG and EEG), heart sounds (PCG) and pulse waveforms (PPG). I usually work on the full signal chain, which means designing the analog front end, writing the firmware, filtering the signal and training the machine learning model that classifies it. I also enjoy optimizing models to run on microcontrollers and small computers, which is known as TinyML and edge AI.

My work in robotics is mainly on perception and control. It covers object and lane detection, inverse kinematics, navigation with reinforcement learning, PID tuning and adaptive control. I also fine-tune small language models for engineering tasks.

I am a very curious person, and I like to explore fields outside the ones I studied. When a project needs something I don't know yet, I learn it as I go, and this has given me a basic knowledge of many different areas. Analog integrated circuit design is one of the areas I am still exploring.

## Research interests

- Biomedical instrumentation and wearable sensors
- Machine learning for ECG, EEG, PCG and other physiological signals
- Embedded systems and machine learning on small, low-power devices (TinyML and edge AI)
- Robot perception, navigation and reinforcement learning
- Control and cyber-physical systems, including learning-based and adaptive control
- Reliable machine learning, especially knowing when a model's prediction can be trusted
- Language models for engineering and scientific text
- Low-cost technology for health care and agriculture
- Analog and biomedical integrated circuit design

## Health monitoring projects

**[CardioPulse](https://github.com/myltiplex1/CardioPulseV2)** is a wearable digital stethoscope that I built for my B.Sc. thesis. It streams heart sounds (PCG) from the chest to a computer over Wi-Fi, where two neural networks classify them and a live dashboard shows the result. It is a research prototype, and the model has so far been tested only on a public heart sound dataset.

**[EEG Sleep Monitor](https://github.com/myltiplex1/eeg-sleep-monitor)** is a portable single-channel recorder that measures EEG during sleep and saves it to a memory card. I designed the analog front end that amplifies and filters the signal, and the parts cost less than 60 US dollars.

**[NeuroNap](https://github.com/myltiplex1/NeuroNap)** is the app I wrote to analyze those recordings. It estimates the stages of sleep and uses a language model to explain the results in plain language. You can [try it online](https://timflash-neuronap.hf.space/).

**Pulse Buddy** is a low-cost PPG pulse monitor that I built with C. T. Suru and S. P. Olayiwola, and it is patented through our university. We made a reflective version and a transmissive version from separate optical parts, so that students can follow the signal through every stage of the circuit.

## Robotics and control projects

**[Maize and Weed Detector](https://github.com/myltiplex1/maize-weed-detector)** is the vision system I developed for my team's weeding robot, which runs a YOLO model on a Raspberry Pi. The training images came from public datasets, including one collected on farms in Nigeria. There is a [live demo](https://maize-weed-detector-lcx64etcepujvmxuefcbnp.streamlit.app/) where you can test it on an image.

**[WeedGuard](https://github.com/myltiplex1/weedguard)** lets an AI agent operate a simulated version of the weeding robot. The agent can plan the work, but a person has to approve the plan before any weed is removed.

**[FruitSort](https://github.com/myltiplex1/FruitSort)** is a robotic arm that detects fruit with a YOLOv5 model, uses inverse kinematics to reach it and sorts it by type. I trained the detector, wrote the kinematics and control code, and built the power circuit. You can watch the [demo video](https://vimeo.com/1116588705).

**QCar** is a small self-driving car made by Quanser. I was responsible for perception when my team took part in the 2025 Quanser ACC Self-Driving Car Competition, which used a virtual version of the car. The code is in two repositories, one for [detecting signs, traffic lights, cones and pedestrians](https://github.com/myltiplex1/QCar-YOLOv5-Perception-Framework) and one for [lane detection](https://github.com/myltiplex1/QCar-Lane-Detection-Framework).

**[PID Tuning Doctor](https://github.com/myltiplex1/pid-tuning-doctor)** is Gemma 3 1B, a small language model, which I fine-tuned with LoRA to diagnose tuning faults in PID controllers. Simple hand-written rules still did better than the model in my tests, so the demo shows both answers side by side.

**Self-tuning controller for a water tank** is my system identification and adaptive control project. I identified models of a simulated tank from test data in MATLAB and Simulink, then designed an adaptive controller that retunes itself when the tank changes. You can [try it on my website](https://enoch-soyinka.vercel.app/projects/self-tuning-tank.html).

## Other projects

**[Vehicle Recognition and Access Control](https://github.com/myltiplex1/SVRACS)** uses deep learning models and optical character recognition on an NVIDIA Jetson Nano to read the license plate, type and color of a vehicle. It then prints an encrypted QR code that is checked when the vehicle leaves.

**[Face and Voice Access Device](https://github.com/myltiplex1/MFA-System-Using-Face-and-Voice-Recognition-for-a-Physical-Access-Device)** opens a door after it has recognized both the face and the voice of an authorized person. You can watch the [demo video](https://vimeo.com/1116588015).

**[Synthex](https://github.com/myltiplex1/Synthex)** uses a language model with retrieval to extract synthesis conditions from research papers on nanomaterials. It won second place at IngeniumSTEM Spring Hacks 2025.

**Solar-powered irrigation system** is a design for farms without grid electricity. I led the team that worked on it, and we received a Bronze Award in the Efficiency for Access Design Challenge 2025.

**Biopotential amplifier chip** is a front end that I designed and simulated in SkyWater 130 nm CMOS technology. I entered it in the IEEE Solid-State Circuits Society IC Design Contest 2026, where it was accepted as a valid solution.

## Teaching

I enjoy sharing what I learn. In 2026 I taught a five-day machine learning course to second-year engineering students, and all the slides and notebooks are in the [Machine Learning Bootcamp](https://github.com/myltiplex1/ml-bootcamp-5-days) repository. I have also been a teaching assistant for Microelectronics and have visited secondary schools as an IEEE STEM Ambassador to teach electronics.

If you are new to electronics, you can start with [Embedded Mini Projects](https://github.com/myltiplex1/embedded-mini-projects), which has small Arduino and ESP8266 projects with wiring guides.

## Publications

- E. O. Soyinka and O. O. Ilori, "A Low-Cost EEG Sleep Monitoring System with YASA-Based Classification and LLM-Assisted Analysis," *Ife Journal of Information and Communication Technology*, vol. 8, 2024.
- E. O. Soyinka, S. P. Olayiwola and A.-M. G. Olakitan, "NER-Based Extraction of Metal Oxide Synthesis Parameters for Gas Sensitivity Using BERT Models," accepted at OAU TekConf. The [code and data](https://github.com/myltiplex1/GasNer) are available.

## Tools I use

| Area | Tools |
|---|---|
| Programming | Python, C, C++, MATLAB, Simulink |
| Machine learning | PyTorch, TensorFlow, scikit-learn, OpenCV, YOLO |
| Embedded systems | ESP32, STM32, Arduino, Raspberry Pi, Jetson Nano |
| Circuit design | LTspice, Xschem, ngspice |

## Contact

You can reach me by [email](mailto:timflash111@gmail.com), on [LinkedIn](https://www.linkedin.com/in/enoch-soyinka-8a7454208) or through [my website](https://enoch-soyinka.vercel.app).
