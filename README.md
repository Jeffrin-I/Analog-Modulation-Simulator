# Analog Modulation Techniques Simulator

An interactive web-based simulator to generate and visualize time-domain input and output waveforms for fundamental analog modulation schemes: **Amplitude Modulation (AM)**, **Frequency Modulation (FM)**, **Double Sideband Suppressed Carrier (DSB-SC)**, and **Single Sideband Suppressed Carrier (SSB-SC)**.

Built as part of the **19EC420 – Analog Communication** coursework at **Saveetha Engineering College**.

---

## Features
- **Four Modulation Schemes:** Switch seamlessly between **AM**, **FM**, **DSB-SC**, and **SSB-SC** (with Upper and Lower Sideband selection).
- **Real-Time Parameter Sliders:** Dynamically adjust Message Amplitude ($A_m$), Message Frequency ($f_m$), Carrier Amplitude ($A_c$), Carrier Frequency ($f_c$), Modulation Index ($\mu$ / $\beta$), and Sampling Rate ($f_s$).
- **Dual Time-Domain Plots:** Simultaneously visualizes the input signals ($m(t)$ and $c(t)$) alongside the modulated output waveform $s(t)$ using **Plotly.js**.
- **Zero Dependencies / Single-File Architecture:** Runs directly in any modern browser with no build step required.

---

## Mathematical Models Implemented

| Modulation Scheme | Time-Domain Equation |
| :--- | :--- |
| **Amplitude Modulation (AM)** | $s(t) = A_c \left[1 + \mu \cos(2\pi f_m t)\right] \cos(2\pi f_c t)$ |
| **Frequency Modulation (FM)** | $s(t) = A_c \cos\left(2\pi f_c t + \beta \sin(2\pi f_m t)\right)$ |
| **DSB-SC** | $s(t) = A_m A_c \cos(2\pi f_m t)\cos(2\pi f_c t)$ |
| **SSB-SC (USB / LSB)** | $s(t) = A_m A_c \left[\cos(2\pi f_c t)\cos(2\pi f_m t) \mp \sin(2\pi f_c t)\sin(2\pi f_m t)\right]$ |

---

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/Jeffrin-I/Analog-Modulation-Simulator.git](https://github.com/Jeffrin-I/Analog-Modulation-Simulator.git)