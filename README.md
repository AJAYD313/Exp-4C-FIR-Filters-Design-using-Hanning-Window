# Design-of-FIR-Filters-using-Hanning-window
#          DESIGN OF FIR DIGITAL FILTERS USING HANNING WINDOW
# AIM: 
          
  To generate design of FIR digital filters using HANNING window using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF
```
clc;
clear;
scf(0);
clf();

// Filter specifications
Fs = 8000;
L = 51;
fc = [1000 0]/Fs;
fb = [1000 2000]/Fs;

// Low Pass Filter
[h1, m1, f1] = wfir("lp", L, fc, "hn", [0 0]);

// High Pass Filter
[h2, m2, f2] = wfir("hp", L, fc, "hn", [0 0]);

// Band Pass Filter
[h3, m3, f3] = wfir("bp", L, fb, "hn", [0 0]);

// Band Stop Filter
[h4, m4, f4] = wfir("sb", L, fb, "hn", [0 0]);

// LPF Output
subplot(2,2,1);
plot(f1*Fs, abs(m1), "b-");
xtitle("FIR Low Pass Filter", "Frequency (Hz)", "Magnitude");
xgrid();

// HPF Output
subplot(2,2,2);
plot(f2*Fs, abs(m2), "b-");
xtitle("FIR High Pass Filter", "Frequency (Hz)", "Magnitude");
xgrid();

// BPF Output
subplot(2,2,3);
plot(f3*Fs, abs(m3), "b-");
xtitle("FIR Band Pass Filter", "Frequency (Hz)", "Magnitude");
xgrid();

// BSF Output
subplot(2,2,4);
plot(f4*Fs, abs(m4), "b-");
xtitle("FIR Band Stop Filter", "Frequency (Hz)", "Magnitude");
xgrid();
```
# OUTPUT for LPF,HPF,BPF, BSF
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c07a1436-f7c2-47da-9539-c7799d0e3956" />

# RESULT
Thus, FIR low-pass, high-pass, band-pass and band-stop filters were designed using the Hanning window technique, and their magnitude responses were numerically verified.
