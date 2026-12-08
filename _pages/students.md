---
title: ""
layout: single
permalink: /students/
author_profile: true
toc: true
---

<div style="text-align:center; margin-bottom: 2rem;">
  <img id="random-student-photo" 
       src="" 
       alt="Student photo" 
       style="max-width: 300px; border-radius: 8px;">
</div>

<script>
  const images = [
    "2026-12-04.jpg",
    "2026-10-BTS.jpeg",
    "2024-dinner.jpg",
    "2024-capstone.jpeg",
    "2023-splatter_painting.jpg",
    "2023-dinner.jpg",
    "2022-06-22.jpg",
    "2019-10-30.jpg",
    "2018-12-04.jpg",
    "2019-04-23.jpeg",
    "2017-09-08.png",
    "2017-06-08.jpg",
    "2015-10-08.jpg",
    "2016-10-03.jpg",
    "NimaRoberto_Vehicle.jpg",
    "Lutz_Vehicle.jpg",
    "Grad2011_3.jpg",
    "IMG_3271_rs.jpg",
    "IMG_3275_rs.jpg",
    "Mountie_2013.jpg",
    "GroupPicture_2012.jpg",
    "IMG_20130702_204028.jpg"
  ];
  <!--const randomImage = images[Math.floor(Math.random() * images.length)];
  document.getElementById("random-student-photo").src = 
    "/assets/images/" + randomImage;-->
  
  let currentIndex = localStorage.getItem("photoIndex");

  if (currentIndex === null) {
    currentIndex = 0;
  } else {
    currentIndex = (parseInt(currentIndex, 10) + 1) % images.length;
  }

  document.getElementById("student-photo").src =
    "/assets/images/" + images[currentIndex];

  localStorage.setItem("photoIndex", currentIndex);
  
</script>

## Students
<details>
<summary><strong>Ph.D. Students</strong></summary>
<div markdown="1">
  
  - Mohammad Taha Askari  
    - UBC 4YF Scholar
  - Elena Dobre
  - Zeyu Hao
     - UBC 4YF Scholar
  - Nikhileswar Kota
  - Idan Roth
  
</div>
</details>

<details>
<summary><strong>M.A.Sc. Students</strong></summary>
<div markdown="1">
  
- Alec Digby
- Ivan Cheung
- Lars Gierull
- Espen Swift
</div>
</details>

---

## Graduated students
<details>
<summary><strong>Ph.D. Graduates</strong></summary>
<div markdown="1">
  
- Selvakumar Tharranetharan (Ph.D.)
  - Thesis: [Characterization and Compensation of Cross-Phase Modulation Using Perturbation Theory in Advanced Optical Transmission Systems](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0456132)
  
- Faramarz Jabbarvaziri (Ph.D.)
  - Thesis: [Advanced Grant-Free NOMA and Hybrid Beamforming Techniques for 5G and Beyond](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0448441)
    
- Mostafa Darabi (Ph.D.)
  - Thesis: [Resource allocation for eMBB and URLLC use cases in 5G and beyond cellular networks](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0445155)

- Yinjia Huo (Ph.D.)
  - Thesis: [Cable health monitoring using power line communications signal and machine learning technique](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0437183)

- Vishnu Rajendran Chandrika (Ph.D.)
  - Thesis: [Enhancing low-cost cellular IoT networks on the sidelink and satellite links](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0422778)

- Rabe Arshad (Ph.D.)
  - Thesis: [Stochastic geometry aided user mobility analysis in heterogeneous wireless networks](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0421061)

- Ali Saberali (Ph.D.)
  - Thesis: [Coded caching: convex optimization and graph theoretical perspectives](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0394742)

- Yanan Sun (Ph.D.)
  - Thesis: [Application of Behind-the-Meter Energy Storage Systems for Household Load Hiding and Frequency Regulation Service](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0394046)

- Mrinmoy Jana (Ph.D.)
  - Thesis: [Faster-than-Nyquist system design for next generation fixed transmission networks](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0385498)

- Gautham Prasad (Ph.D.)
  - Thesis: [In-Band Full-Duplex Power Line Communications](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0377128)

- Faribar Aalamifar (Ph.D.)
  - Thesis: [Analysis and Optimization of Communication Technologies for Smart Grid Applications](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0368720)

- Md. Jahidur Rahman (Ph.D.)
  - Thesis: [Interference mitigation and alignment for interference-limited communication systems](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0362403)

- Hao Ma (Ph.D.)
  - Thesis: [Coordinated Transmission for Visible Light Communication Systems](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0357180)

- Naveen Mysore Balasubramanya (Ph.D.)
  - Thesis: [Enhancements to the Long Term Evolution (LTE) Standard for Facilitating the Internet of Things (IoT)](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0347534)

- Ayman Mostafa (Ph.D.)
  - Thesis: [Physical-Layer Security for Visible-Light Communication Systems](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0345607)

- Julien Renard (Ph.D.)
  - with Prof. Horlin, jointly at UBC and Université Libre de Bruxelles
  - Thesis: [Spectrum Sensing for Cognitive Radios: Improving Robustness to Impulsive Noise](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0305018)

- Nikola Zlatanov (Ph.D.)
  - main supervisor Prof. R. Schober
  - Thesis: [Novel Protocols for the Two-Hop Half-Duplex Relay Network](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0166356)

- Nima Taherinejad (Ph.D.)
  - co-supervised by Prof. S. Mirabbasi
  - Thesis: [Power line communications in vehicles: Channel measurements and impedance matching networks](https://circle.ubc.ca/handle/2429/52749)

- Imtiaz Ahmed (Ph.D.)
  - main supervisor Prof. R. Schober
  - Thesis: [Resource Allocation in Wireless Systems with Conventional and Energy Harvesting Nodes](https://circle.ubc.ca/handle/2429/50857)

- Ghasem Naddafzadeh Shirazi (Ph.D.)
  - Thesis: [Optimization in Wireless Sensor and Machine-Type Communication Networks](https://circle.ubc.ca/handle/2429/46658)

- Zahra Ahmadian (Ph.D.)
  - Thesis: [Multiuser Pre-Filtered Ultra-Wideband Systems](https://circle.ubc.ca/handle/2429/45592)

- Roee Diamant (Ph.D.)
  - Thesis: [Spatial Reuse Scheduling and Localization for Underwater Acoustic Communication Networks](https://circle.ubc.ca/handle/2429/44893)

- Azad Ravanshid (Ph.D.)
  - at University of Erlangen-Nurnberg, with Prof. J. Huber
  - Thesis: [Rateless-Coded Cooperative Communications for Wireless Networks](http://opus4.kobv.de/opus4-fau/frontdoor/index/index/docId/3530)

- Mohammad Mohammadnia-Avval (Ph.D.)
  - Thesis: [Analysis and design of OFDM systems: Loading and nonlinear distortion mitigation](https://circle.ubc.ca/handle/2429/37610)

- Trung Thanh Nguyen (Ph.D.)
  - Thesis: [Binary-Coded Modulation and Applications in Free-Space Optics](https://circle.ubc.ca/handle/2429/33145)

- Jeebak Mitra (Ph.D.)
  - Thesis: [Reliable communication in non-Gaussian environments: Receiver design and analytical aspects](http://hdl.handle.net/2429/24695)

- Tariq Al-Khasib (Ph.D.)
  - co-supervised by Prof. H. Alnuweiri
  - Thesis: [Resource allocation and optimization for multiple-user legacy and cognitive radio systems](http://hdl.handle.net/2429/24588)

- Anand Oka (Ph.D.)
  - Thesis: [Towards Vaulting the Hurdle of Short Lifetimes in Wireless Sensor Networks: Distributed Algorithms and UWB Impulse Radio](http://hdl.handle.net/2429/11080)

- Anna-Marie Silvester (Ph.D.)
  - Thesis: [Space-Time Continuous-Phase Modulation](Preprints/Anna_Maries_Thesis.pdf)

- Christopher Snow (Ph.D.)
  - co-supervised with Prof. R. Schober
  - Thesis: [Multiband OFDM for Ultra-Wideband Wireless Communication](https://circle.ubc.ca/dspace/handle/2429/318)

- Volker Pauli (Ph.D.)
  - at University of Erlangen-Nurnberg, with Prof. J. Huber
  - Thesis: [Design and Analysis of Low-Complexity Noncoherent Detection Schemes](Preprints/PhDThesis_VolkerPauli.pdf)

</div>
</details>

<details>
<summary><strong>MASc Graduates</strong></summary>
<div markdown="1">
- Francis Chambers (M.A.Sc.)
  - Thesis: [Network and Fault Parameter Estimation and the Cramér-Rao Lower Bound in Power Line Communications](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0455859)
  
- Chinmoyee Chakraborty (M.A.Sc.)
  - Thesis: [Channel Estimation and Reduced-State Equalization for Talkative Power Conversion](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0452683)
  
- Flynn Dowey (M.A.Sc.)
  - Thesis: Deep Q-Learning Aided K-Means Clustering Protocol for Optimizing Network Lifetime in Wireless Sensor Networks

- Idan Roth (M.A.Sc.)
  - Thesis: [Learning to Calibrate: Graph Neural Network for Online Calibration of Phase Shifters in Hybrid Beamforming Systems](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0447182)

- Marley Beckett (M.A.Sc.)
  - Thesis: [Harnessing RF Energy for Sustainable Power in Ambient IoT Devices](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0447070)

- Xi Lu (M.A.Sc.)
  - Thesis: [Neural networks in application to dolphin whistle detection and generation](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0438552)

- Mitchell Nichols (M.A.Sc.)
  - Thesis: [Fully connected optical beamforming network using microring weight banks](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0431626)

- Mehdi Saeidi (M.A.Sc.)
  - Thesis: [Hardware implementation of a multicarrier faster-than-Nyquist decoder](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0422011)

- Shenghang Luo (M.A.Sc.)
  - Thesis: [Model based machine learning techniques for fiber nonlinearity compensation](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0420692)

- Mohammad Taha Askari (M.A.Sc.)
  - Thesis: [Interplay between Fiber Nonlinearity and Probabilistic Amplitude Shaping](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0418426)

- Prasham Jain (M.A.Sc.)
  - Thesis: [Machine Learning Aided Non-Linear Interference Compensation for Optical Fiber Communication Systems](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0415785)

- Seyedrazieh Bayati (M.A.Sc.)
  - Thesis: [Machine learning-assisted CRAN design with hybrid RF/FSO and full-duplex self-backhauling](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0395114)

- Jordan Naterer (M.A.Sc.)
  - Thesis: [Modular spectrum utilization for next-generation fixed transmission networks](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0392708)

- Lazar Atanackovic (M.A.Sc.)
  - Thesis: [Machine learning inspired ship-radiated noise modelling and cancellation for underwater acoustic communication systems](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0392501)

- Roee Bar (M.A.Sc.)
  - Thesis: [In-Vehicle Powerline Communication Using Software-Defined Radio](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0307515)

- Manyou Ma (M.A.Sc.)
  - co-supervised with Prof. R. Rohling
  - Thesis: [A Comparative Evaluation of Two Synthetic Aperture with Virtual Source Beamforming Methods in Biomedical Ultrasound](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0223123)

- Michelle Clark (M.A.Sc.)
  - Thesis: [Improving the Feasibility of Energy Disaggregation in Very High- and Low-Rate Sampling Scenarios](https://circle.ubc.ca/handle/2429/54873)

- Philip Mark (M.A.Sc.)
  - Thesis: [Ethernet over Light](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0167659)

- Yifei Zhuang (M.A.Sc.)
  - Thesis: [Physical Layer Security in MIMO Power Line Communication Networks](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0166958)

- Mohamed Ahmed (M.A.Sc.)
  - Thesis: [Inference and Communications over Power Lines](https://circle.ubc.ca/handle/2429/44954)

- Kyle Kotowick (M.A.Sc.)
  - co-supervised with Prof. R. Rohling
  - Thesis: [Advances in Synthetic Aperture, Compounded Plane Wave, and Spatially Encoded Excitation Techniques for Fast Ultrasonography](https://open.library.ubc.ca/cIRcle/collections/ubctheses/24/items/1.0074121)

- Dana Hoffmann (M.A.Sc.)
  - Thesis: [Multiuser Detection for Transmit-Only Active RFID](https://circle.ubc.ca/handle/2429/39892)

- Xiaolang Zhang (M.A.Sc.)
  - co-supervised with Prof. S. Mirabbasi
  - Thesis: [A Programmable-Gain Amplifier and an Active Inductor for In-Vehicle Power Line Communications](https://circle.ubc.ca/handle/2429/37014)

- Kung-Chung Lee (M.A.Sc.)
  - Thesis: [Localization Systems Using Signal Strength Fingerprinting](https://circle.ubc.ca/handle/2429/28750)

- Alireza Kenarsari (M.A.Sc.)
  - Thesis: Rehashing Bit-Interleaved Coded Modulation

- Ali Abdul-Hussein (M.A.Sc.)
  - Thesis: Rateless Codes – Decoding and Applications

- Jingjun Li (M.A.Sc.)
   - co-supervised by Prof. C. Leung
   - Thesis: Detection, Channel Estimation, and Interference Suppression for DS-UWB

- Zahra Ahmadian (M.A.Sc.)
  - Thesis: Performance Analysis for IEEE 802.15.4a UWB Systems

- Trung Thanh Nguyen (M.A.Sc.)
  - Thesis: PAR Reduction in OFDM Systems by Multiple Signal Representation

- Siddharth Srinivasan (M.A.Sc.)
  - Thesis: Gallager's Random Coding Exponent for Differential Space-Time Modulation

- Jeebak Mitra (M.A.Sc.)
  - Thesis: Serial Concatenation of Simple Codes with Differential Modulations

- Noha Ibrahim (M.A.Sc.)
  - Thesis: Bluetooth Receiver Design Based on Laurent's Decomposition

- Ambuj Parihar (M.A.Sc.)
  - co-supervised with Prof. R. Schober
  - Thesis: Equalization for DS-UWB Systems

- Jeff Liu (M.A.Sc.)
  - co-supervised by Prof. C. Leung
  - Thesis: Low-Complexity Iterative Decoding for Bit-Interleaved Coded Modulation

- Mani Jain (M.A.Sc.)
  - co-supervised with Prof. R. Schober
  - Thesis: Noncoherent Sequence Detection Receiver for Bluetooth Systems

</div>
</details>
