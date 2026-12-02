# Wireless Communications Study Notes
###### tags: `Wireless Communications`

## :notebook_with_decorative_cover: Personal Information
- Name: 陳祥寧 (CHEN,HSIANG-NING)
- Number: M11502284
- Research Direction: O-RAN
- Briefly summarize your background and why you want to take this course:

My research focuses on 5G networks and O-RAN. I am taking this course to deepen my understanding of advanced wireless communication principles and enhance my expertise in protocol design, aiming to strengthen my technical foundation for my ongoing research.

## :notebook_with_decorative_cover: Assignment

- **LAB0: Basic wireshark operation and capture** & **LAB1: Analyzing UE–gNB Connectivity in an OAI 5G SA Network**
    - Assignment Information: [Lab0](https://hackmd.io/@Z4OmT2gcTXeLxBPXrn-2SQ/ry3RfjvFMg) & [Lab1](https://hackmd.io/A4w9WqU8R4mYgvaWxj6J1A?view)
    - **Deadline : 12:00, Sep. 28**
    - Goal:
        - LAB0: This is an example for Wireshark installing.You need to install the wirwshark application on your own laptop and know how to use it. No matter in Window or Linux system.
        - LAB1: In this lab, you will use Wireshark to analyze how a UE establishes an RRC connection with an OAI gNB and then registers with the 5G Core.
    - delivery: [陳祥寧 Lab0 & Lab1](https://hackmd.io/@8HeO_KsQT6K0ZxqztxjGNg/Bkm2x0CFGx)
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSeY8uVnBUwJ6l6CwQ6arx3JHthTJupHBeA2WwyD-EUIYqHHrg/viewform?usp=publish-editor) (DL: 23:59, Sep. 30)
      

- **LAB2 : gNB TDD Traffic Analysis**
    -  Assignment Information: [Lab2](https://hackmd.io/@Z4OmT2gcTXeLxBPXrn-2SQ/BJkbO0juze)
    -  **Deadline : 12:00, Nov. 9**
    - Goal:
In this lab,you will compare three 5-second UDP iperf3 tests. You will learn how TDD slot allocation can affect downlink and uplink performance.
    - delivery: [陳祥寧 Lab2](https://github.com/JackChen1517/WC-2026-M11502284-Jack/blob/main/lab2/lab2_report.md)
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLScz-Kt_9ArkXOl8sG99549xqGK7W7vAqoY4lbbc3ph03zvFaw/viewform?usp=publish-editor) (DL: 23:59, Nov. 11)

- **LAB3 : Deploying a 5G Standalone Network Using OpenAirInterface**
    -  Assignment Information: [Lab3](https://hackmd.io/_13mS4lLSY-pVwvtiHfPMw)
    -  **Deadline : 12:00, Nov. 16**
    - Goal:
In this lab, you will deploy your own 5G Standalone (SA) network using OpenAirInterface (OAI), verify the complete connection, investigate RFsimulator communication, perform active network measurements, and troubleshoot a controlled connection failure.
    - delivery: [陳祥寧 Lab3](https://github.com/JackChen1517/WC-2026-M11502284-Jack/blob/main/lab3/lab3_report.md)
    -  [ ] Peer review : [Vote the Top3](https://forms.gle/Mvza68DFBzPcZXfW6) (DL: 23:59, Nov. 18)

- **LAB4 : 5G CU/DU Split Deployment and F1-C/F1-U Analysis**
    -  Assignment Information: [Lab4](https://hackmd.io/uMmEMQrUSvay4aWaGphB7g)
    -  **Deadline : 12:00, Nov. 23**
    - Goal:
Replace the monolithic gNB from Lab 3 with a split gNB-CU and gNB-DU. Capture and analyze both F1-C (F1AP over SCTP) and F1-U (GTP-U over UDP) in a single PCAP file. Verify that the UE can still establish a PDU session and reach the external data network.
    - delivery: [陳祥寧 Lab4](https://github.com/JackChen1517/WC-2026-M11502284-Jack/blob/main/lab4/lab4_report.md)
    -  [ ] Peer review : [Vote the Top3](https://forms.gle/dZknk7FfgeMVy5gW8) (DL: 23:59, Nov. 25)

- **LAB5 : From Initial Access to RRC Connection Setup**
    -  Assignment Information: [Lab5](https://github.com/zongyi0311/WC-course-2026/blob/main/Lab5/Lab5.md)
    -  **Deadline : 12:00, Nov. 30**
    - Goal:
Using the supplied UE log, gNB log and MAC-NR PCAP from one successful OAI run, reconstruct how a UE goes from cell search and initial synchronization through MIB/SIB1, the 4-step Random Access (Msg1–Msg4) and RRCSetupComplete to RRC_CONNECTED, and draw the Initial Access MSC.
    - delivery: [陳祥寧 Lab5](https://github.com/JackChen1517/WC-2026-M11502284-Jack/blob/main/lab5/lab5_report.md)
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSfpKvx7YearQIE6tBgbepTxCc5qGPC8sktOcpu58qNb8HB_iA/viewform) (DL: 23:59, Dec. 2)

- **LAB6 : NTN Initial Access and RRC Connection Setup**
    -  Assignment Information: [Lab6](https://github.com/zongyi0311/WC-course-2026/blob/main/Lab6/Lab6.md)
    -  **Deadline : 12:00, Dec. 7**
    - Goal:
Use the OAI RFsimulator with a transparent LEO satellite channel model to observe how a UE synchronizes under long propagation delay and Doppler shift, reads MIB/SIB1/SIB19, completes Random Access (Msg1–Msg4) and reaches RRC_CONNECTED, then compare the NTN procedure with the terrestrial one from Lab 5.
    - delivery: [陳祥寧 Lab6](https://github.com/JackChen1517/WC-2026-M11502284-Jack/blob/main/lab6/lab6_report.md)
    -  [ ] Peer review : Vote the Top3 (DL: 23:59, Dec. 9)
