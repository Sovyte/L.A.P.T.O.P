
# L.A.P.T.O.P. (Lung Analysis & Portable Testing Operating Platform) 🫁

L.A.P.T.O.P. is an AI-integrated, non-invasive breathalyzer prototype designed to detect volatile organic compound (VOC) biomarkers associated with lung cancer.

## 🚀 Key Features
- **Alveolar Gating:** Real-time $CO_2$ monitoring ensures deep-lung air sampling.
- **Differential Sensing:** Automatic room-air baseline subtraction to eliminate environmental noise.
- **Explainable AI (XAI):** Visualizes gas resistance curves and radar plots for transparency.
- **Ephemeral Reporting:** Hardware-generated QR codes for secure, temporary data handoff.
- **Industrial Build:** SLA-printed enclosure with magnetic quick-access lid and moisture management.

## 🛠 Hardware Stack
- **Compute:** Raspberry Pi 4 Model B
- **Sensing:** Bosch BME688 (Gas/AI) & Sensirion SCD41 ($CO_2$)
- **Actuation:** 12V Mini Vacuum Pump with PWM control
- **Display:** Dual 1.3" OLEDs (Horizontal/Vertical)
- **Power:** USB-C PD with 12V/5V Regulation
- **Enclosure:** Custom SLA Resin with Neodymium Magnet Pockets

## 💻 Software Stack
- **OS:** Raspberry Pi OS (64-bit)
- **Language:** Python 3.10+
- **Inference:** TensorFlow Lite / Bosch BSEC 2.0
- **Signal Processing:** NumPy, Pandas, Scikit-Learn
- **Interface:** Luma.OLED, Pillow, FastAPI (for report hosting)

## 📊 Scientific Foundation
L.A.P.T.O.P. operates on the Arrhenius Equation to differentiate gas signatures via thermal cycling:

$$k = A e^{-\frac{E_a}{RT}}$$

Environmental compensation is handled via the Ideal Gas Law to ensure cross-climate stability:

$$PV = nRT$$

## 📂 Installation & Usage
1. Clone the repo: `git clone https://github.com/user/laptop-enose`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the calibration: `python3 calibrate.py`
4. Start the diagnostic service: `python3 main.py`
