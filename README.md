# Quantum-BCI-Motor-Imagery
 Completed QML vs Classical vs Hybrid BCI benchmark (83.33% QNN / 91.67% Classical / 83.33% Hybrid)
# Quantum-Classical Brain-Computer Interface (BCI) for Full-Dive VR

### Vision
As we enter the era of Artificial General Intelligence (AGI) and Neural Interfaces, the next frontier of human experience lies in **Full-Dive Virtual Reality**. Decoding high-dimensional human neural signals in real time with zero latency requires computational paradigms beyond classical silicon. 

This repository serves as my foundational benchmark exploring **Quantum Machine Learning (QML)** applied to human Electroencephalography (EEG) motor imagery data—bridging the gap between quantum algorithms, neurotechnology, and immersive virtual worlds.

---

### Experiment Overview & Results
In this project, I evaluated three distinct neural architectures on real human brainwave recordings (PhysioNet EEG Motor Movement/Imagery Dataset) to classify left-hand vs. right-hand motor intent:

| Architecture | Framework | Qubits | Test Accuracy |
| :--- | :--- | :---: | :---: |
| **Pure Quantum Neural Network (VQC)** | PennyLane | 4 | **83.33%** |
| **Classical Neural Network (MLP)** | PyTorch | N/A | **91.67%** |
| **Hybrid Quantum-Classical QNN** | PyTorch + PennyLane (`TorchLayer`) | 4 | **83.33%** |

### Key Scientific Takeaway
On low-dimensional, filtered EEG features (4 CSP components), classical neural networks maintain a slight edge (91.67%) due to mature gradient optimization, while 4-qubit quantum and hybrid architectures achieve competitive accuracy (83.33%) with minimal parameters. Future iterations of this research will scale up to high-dimensional multi-channel raw neural data, where quantum entanglement and Hilbert space mapping are theorized to unlock exponential advantages for real-time Full-Dive VR decoding.

### Tech Stack
* **Quantum Computing:** PennyLane
* **Deep Learning:** PyTorch, Scikit-Learn
* **Neuroscience / Signal Processing:** MNE-Python (Common Spatial Patterns & Mu/Beta band filtering)

---

### About the Author
**2.07m (6'9") Basketball Athlete (Targeting NCAA D1 / Stanford & NBA) | Aspiring Quantum Computer Scientist**

Driven by the belief that peak physical performance and frontier science belong together. My mission is to push the boundaries of human potential both on the basketball court and in the lab—building the quantum software architectures that will power the next generation of Brain-Computer Interfaces and Full-Dive VR.
