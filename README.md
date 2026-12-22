# ECG Stress Detection

This project is to develop an end to end embedded ECG system to detect stress real time. 

Objectives 
- Fabricate ECG acquisition PCB 
- Characterize analog amplification, filtering, freqeuncy response and noise
- Implement acquistion using ADC
- Develop real-time firmware with C and FreeRTOS
- Implement Pan-Tompkins ECG processing and R-peak detection
- Extract features and estimate baselines for stress detection 
- Compare different apporaches for state detection 
- Develop application for data-logging and real time visualization 


Tools/Technology 
Hardware: ESP32, external ADC, op-amps, filtering 
Software: C, Python, MATLAB, FreeRTOS 
Tools: KiCad, LTSpice, Git
Communications: SPI, UART, Bluetooth Low Energy


Signal Acquisition --> ADC --> Real-time Processing --> Stress Estimation--> Monitering Application


LTspcice results
- Low Pass- 42 Hz
- High Pass- 0.48 Hz
- AD620 modeled as voltage controlled voltage source, 5.49 kohm resistor
- Analog output --> -0.09, 0.50 V
- ADC conditioning output --> 1.64-1.74 V 

