# NeuroFlare: Brain-Computer Interface (BCI) & Bionic Arm Journey

Welcome to the **NeuroFlare** repository! This project documents my journey in building a Brain-Computer Interface (BCI) driven bionic arm from scratch. 

Rather than jumping straight into writing code or using pre-packaged datasets, this repository serves as my structured learning log and development environment. It covers the entire pipeline: from acquiring raw biological signals to digital signal processing, running embedded machine learning (TinyML), and orchestrating real-time motor control via an RTOS architecture using C/C++.

---

## 🗺️ The Learning Roadmap & Architecture

This project is divided into four main modules. Below are the objectives, core concepts, and academic resources for each phase.

### Module 1: Neurophysiology & Data Acquisition (The Nature of the Signal)
**Objective:** Understand the analog electrical activity in the brain and muscles, and successfully transfer this data to the digital realm (C++ environment) losslessly and at the correct frequency.
* **Concepts:** Brain waves (Mu, Beta rhythms), Nyquist-Shannon Sampling Theorem ($f_s \ge 2f_{max}$), ADC (Analog-to-Digital Converter) fundamentals, SPI/I2C communication protocols.
* **Literature & Documentation:**
    * *Medical Instrumentation: Application and Design* by John G. Webster (Core text for bio-signal hardware).
    * *Texas Instruments ADS1299 Datasheet* (Industry standard for EEG front-ends).
* **Video Resources:**
    * [Neuromatch Academy (NMA)] Biological Neuron Models.
    * [Neuromatch Academy (NMA)] Projects Datasets (Understanding how global EEG data is structured).

### Module 2: Digital Signal Processing (DSP - The Cleaning Phase)
**Objective:** Clean the noisy raw signals coming from the hardware, filtering out powerline interference (50/60Hz) and involuntary muscle artifacts (e.g., eye blinks).
* **Concepts:** Fast Fourier Transform (FFT), Digital Filter Design (High-pass, Low-pass, Notch), Mathematical implementation of IIR and FIR filters in C++.
* **Literature & Documentation:**
    * *Understanding Digital Signal Processing* by Richard G. Lyons.
* **Video Resources:**
    * [Neuromatch Academy (NMA)] Linear Systems (Math behind LTI systems).
    * [Neuromatch Academy (NMA)] Dimensionality Reduction (Specifically ICA for artifact removal).
    * [MIT OCW] 6.003 Signals and Systems.

### Module 3: Embedded AI (TinyML - The Decision Phase)
**Objective:** Extract the "intent" (e.g., clench fist, extend finger) from the cleaned signal in real-time, executing locally on a low-RAM microcontroller (Edge AI) rather than a cloud server.
* **Concepts:** Feature Extraction (Bandpower calculation), Edge AI concepts, lightweight classification algorithms for MCUs (SVM, Logistic Regression).
* **Literature & Documentation:**
    * *TinyML: Machine Learning with TensorFlow Lite on Arduino and Ultra-Low-Power Microcontrollers* by Pete Warden & Daniel Situnayake.
* **Video Resources:**
    * [Neuromatch Academy (NMA)] Machine Learning: GLM & Model Fitting.
    * [Harvard edX] TinyML Professional Certificate.

### Module 4: Real-Time Control (RTOS & Actuation)
**Objective:** Ensure that data reading, signal processing, AI inference, and motor control tasks run concurrently and safely without blocking each other (avoiding race conditions).
* **Concepts:** PWM and servo motor control, Asynchronous thread management, Task Scheduling, Data Race prevention (`std::mutex`, `std::atomic`).
* **Literature & Documentation:**
    * *Modern Operating Systems* by Andrew S. Tanenbaum.
    * *Real-Time Concepts for Embedded Systems* by Qing Li.
    * *Practical UML Statecharts in C/C++* by Miro Samek.
* **Video Resources:**
    * [YouTube] Quantum Leaps, LLC (Miro Samek) - *Modern Embedded Systems Programming* (Event-driven programming in C/C++).

---

## 📝 Development Logs & Notes
*(This section will be updated regularly with daily/weekly learning logs, code snippets, hardware schematics, and debugging notes.)*

* **[Date]** - Initialized repository and defined the 4-module roadmap.
* **[Date]** - ...