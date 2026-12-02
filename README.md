# Analog Modulation Techniques Simulator

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_Simulator-2563eb?style=for-the-badge&logo=google-chrome&logoColor=white)](https://jeffrin-i.github.io/Analog-Modulation-Simulator/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)]()
[![Plotly.js](https://img.shields.io/badge/Plotly.js-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)]()

**Live Interactive Web App:** [https://jeffrin-i.github.io/Analog-Modulation-Simulator/](https://jeffrin-i.github.io/Analog-Modulation-Simulator/)

---

## Overview
The **Analog Modulation Techniques Simulator** is an interactive, browser-based educational and engineering visualization tool built to demonstrate fundamental continuous-wave analog modulation schemes in real time:
- **Amplitude Modulation (AM)**
- **Frequency Modulation (FM)**
- **Double Sideband Suppressed Carrier (DSB-SC)**
- **Single Sideband Suppressed Carrier (SSB-SC)** — supporting both **Upper Sideband (USB)** and **Lower Sideband (LSB)** generation.

Designed as part of the **19EC420 – Analog Communication** coursework at **Saveetha Engineering College**, the application allows students and engineers to adjust carrier and message parameters dynamically and observe instantaneous changes in time-domain waveforms without any local software installation.

---

## Key Features
- **Instant Live Simulation:** Hosted directly on GitHub Pages with zero backend dependencies or build steps.
- **Interactive Parameter Controls:** Real-time sliders with live value readouts for:
  - Message Signal Amplitude ($A_m$) and Frequency ($f_m$)
  - Carrier Signal Amplitude ($A_c$) and Frequency ($f_c$)
  - Modulation Index ($\mu$ for AM, $\beta$ for FM)
  - Sampling Rate ($f_s$) for high-resolution time-domain plotting
- **Dual Synchronized Time-Domain Plots:**
  - **Top Plot:** Displays the baseband message signal $m(t)$ overlaid on the unmodulated carrier signal $c(t)$.
  - **Bottom Plot:** Displays the resulting modulated output signal $s(t)$ across two complete cycles of the message waveform.
- **Dynamic Equation Banner:** Automatically updates the governing mathematical equation on screen whenever you switch between modulation schemes.

---

## Mathematical Formulation

Let the baseband message signal be $m(t) = A_m \cos(2\pi f_m t)$ and the high-frequency carrier signal be $c(t) = A_c \cos(2\pi f_c t)$.

| Modulation Technique | Governing Time-Domain Equation | Key Signal Characteristics |
| :--- | :--- | :--- |
| **Amplitude Modulation (AM)** | $s(t) = A_c \left[1 + \mu \cos(2\pi f_m t)\right] \cos(2\pi f_c t)$ | Carrier amplitude varies linearly with $m(t)$; modulation index $\mu = A_m / A_c$. |
| **Frequency Modulation (FM)** | $s(t) = A_c \cos\left(2\pi f_c t + \beta \sin(2\pi f_m t)\right)$ | Constant envelope; instantaneous frequency deviates proportionally to $m(t)$ with index $\beta = \Delta f / f_m$. |
| **DSB-SC** | $s(t) = A_m A_c \cos(2\pi f_m t)\cos(2\pi f_c t)$ | Suppresses unmodulated carrier for higher power efficiency; exhibits $180^\circ$ phase reversals at zero crossings. |
| **SSB-SC (USB / LSB)** | $s(t) = A_m A_c \left[\cos(2\pi f_c t)\cos(2\pi f_m t) \mp \sin(2\pi f_c t)\sin(2\pi f_m t)\right]$ | Uses phase-shift (Hilbert transform) cancellation to transmit a single sideband, halving transmission bandwidth. |

---

## Technology Stack
- **Frontend Structure & Styling:** HTML5, Modern CSS3 (Responsive Grid & Flexbox Dashboard Layout)
- **Signal Computation Engine:** Vanilla JavaScript (ES6+)
- **Data Visualization:** Plotly.js (`v2.32.0`) for interactive, responsive time-domain waveform rendering
- **Deployment:** GitHub Pages

---

## Running Locally

If you wish to run or modify the simulator offline:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Jeffrin-I/Analog-Modulation-Simulator.git](https://github.com/Jeffrin-I/Analog-Modulation-Simulator.git)
