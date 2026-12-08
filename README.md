# FIR-FILTER-DESIGN
# EXP 4 d: Design-of-FIR-Digital-Filter-using-Blackman-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Blackman-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
```

clc;
close;

// Get input values
M = input('Enter the Odd Filter Length = ');
Wc = input('Enter the Digital Cut off frequency = ');

// Calculate center value
alpha = (M - 1)/2;

// Ideal Low Pass Filter coefficients
for n = 1:M
    if (n == alpha + 1) then
        hd(n) = Wc/%pi;
    else
        hd(n) = sin(Wc*((n-1)-alpha)) / (((n-1)-alpha)*%pi);
    end
end

// Bartlett Window
for n = 1:M
    W(n) = 1 - (2*abs((n-1)-((M-1)/2))/(M-1));
end

// Windowing method
h = hd .* W;

disp(h, 'Filter Coefficients are');

// Frequency response
[hzm, fr] = frmag(h, 256);

// Magnitude response
subplot(2,1,1);
plot(2*fr, hzm);
xlabel('Normalized Digital Frequency w');
ylabel('Magnitude');
title('Frequency Response of FIR LPF using Bartlett Window');

// Magnitude response in dB
hzm_dB = 20*log10(hzm);

subplot(2,1,2);
plot(2*fr, hzm_dB);
xlabel('Normalized Digital Frequency w');
ylabel('Magnitude in dB');
title('Frequency Response of FIR LPF using Bartlett Window');
```

# MANUAL CALCULATION:

<img width="1053" height="1600" alt="image" src="https://github.com/user-attachments/assets/b7997c0a-71f1-44a6-8514-d672b4c3566b" />

<img width="865" height="1600" alt="image" src="https://github.com/user-attachments/assets/7e5cbc66-b0dc-4af4-836d-57951d09b2c1" />


# OUTPUT: 


# RESULT: 

Thus design of low pass FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of HIGH pass FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of BAND pass FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


# OUTPUT: 


# RESULT: 
Thus design of BAND STOP FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.
