# FIR-FILTER-DESIGN
# EXP 4 A: Design-of-FIR-Digital-Filter-using-Rectangular-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Rectangular-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc ; 

close ; 
M=input('Enter the Odd Filter Length ='); 

Wc=input('Enter the Digital Cut off frequency ='); 

alpha= (M -1)/2 // Center Value 

for n = 1:M 

if (n ==alpha+1) 

hd(n) = Wc/ %pi ; 

else 

hd(n) = sin(Wc *((n -1)-alpha)) /(((n -1)-alpha)*%pi); 

end 

end 

// Rectangular Window 

for n = 1:M 

W(n) = 1; 

end 

//Windowing filter coefficients 

h = hd.*W; 

disp(h,'Filter Coefficients are') 

[hzm,fr]= frmag (h,256) ; 

subplot(2 ,1 ,1) 

plot(2*fr, hzm) 

xlabel( ' Normalized Digital Frequency w'); 

ylabel( 'Magnitude '); 

title( ' Frequency Response of  FIR LPF using Rectangular Window ') 

hzm_dB = 20* log10 (hzm); 

subplot (2 ,1 ,2); 

plot(2*fr , hzm_dB); 

xlabel( ' Normalized Digital Frequency W' ); 

ylabel( 'Magnitude in dB'); 

title('Frequency Response of FIR LPF using Rectangular Window');

<img width="2160" height="1569" alt="image" src="https://github.com/user-attachments/assets/01f4fbfe-cdc3-463b-a46d-8578b54d885b" />

<img width="1535" height="2560" alt="image" src="https://github.com/user-attachments/assets/6440da2a-89b2-47cb-8609-8f8437c7ac13" />
<img width="1710" height="2560" alt="image" src="https://github.com/user-attachments/assets/41b8eef2-c460-44de-b810-28e73f55571b" />


# OUTPUT: 
<img width="1772" height="2560" alt="image" src="https://github.com/user-attachments/assets/ff1224a8-3829-4f82-90e6-0e221ddbc934" />


# RESULT: 

Thus design of low pass FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc;

clear;

close;



N = 21;              

wc = %pi / 2;         

alpha = (N - 1) / 2;  



hd = zeros(1, N);

for n = 0 : N-1

    if n == alpha then
    
        hd(n+1) = 1 - (wc / %pi);
    else
    
    
        hd(n+1) = -sin(wc * (n - alpha)) / (%pi * (n - alpha));
    end
    
end

w = ones(1, N);     

h = hd .* w;         

[H, w_freq] = frmag(h, 256); 

figure;

subplot(2, 1, 1);

plot2d3(0:N-1, h);          

plot(0:N-1, h, 'ro');       

xtitle('Impulse Response', 'n', 'h(n)');

xgrid(1);

subplot(2, 1, 2);

H_dB = 20 * log10(H);       

plot(w_freq, H_dB);

xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');

xgrid(1);

# OUTPUT: 
<img width="1600" height="744" alt="image" src="https://github.com/user-attachments/assets/72e3395d-633f-4b76-9755-12c2bdcb6b09" />


# RESULT: 
Thus design of HIGH pass FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc;
clear;
close;

N = 21;               

wc1 = %pi / 4;        

wc2 = 3 * %pi / 4;    

alpha = (N - 1) / 2;  

hd = zeros(1, N);

for n = 0 : N-1

    if n == alpha then
    
        hd(n+1) = (wc2 - wc1) / %pi;
    else
    
    
        hd(n+1) = (sin(wc2 * (n - alpha)) - sin(wc1 * (n - alpha))) / (%pi * (n - alpha));
    end
    
end

w = ones(1, N);      

h = hd .* w;         

[H, w_freq] = frmag(h, 256); 

figure;

subplot(2, 1, 1);

plot2d3(0:N-1, h);          

plot(0:N-1, h, 'ro');       

xtitle('Impulse Response', 'n', 'h(n)');

xgrid(1);


subplot(2, 1, 2);

H_dB = 20 * log10(H);       

plot(w_freq, H_dB);

xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');

xgrid(1);


# OUTPUT: 

<img width="1917" height="893" alt="image" src="https://github.com/user-attachments/assets/00f837a3-32c5-4904-a31c-c8160b6f9e04" />

# RESULT: 
Thus design of BAND pass FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 


clc;

clear;

close;

N = 21;               

wc1 = %pi / 4;        

wc2 = 3 * %pi / 4;    

alpha = (N - 1) / 2;  

hd = zeros(1, N);

for n = 0 : N-1

    if n == alpha then
    
        hd(n+1) = 1 - ((wc2 - wc1) / %pi);
    else
    
    
        hd(n+1) = (sin(wc1 * (n - alpha)) - sin(wc2 * (n - alpha))) / (%pi * (n - alpha));
    end
    
end
w = ones(1, N);      

h = hd .* w;         

[H, w_freq] = frmag(h, 256); 

figure;

subplot(2, 1, 1);

plot2d3(0:N-1, h);          

plot(0:N-1, h, 'ro');       

xtitle('Impulse Response', 'n', 'h(n)');

xgrid(1);

subplot(2, 1, 2);

H_dB = 20 * log10(H);       

plot(w_freq, H_dB);

xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)');

xgrid(1);


# OUTPUT: 

<img width="1917" height="892" alt="image" src="https://github.com/user-attachments/assets/67eb2e3f-0387-4184-9393-3e3f86e6ed6b" />

# RESULT: 
Thus design of BAND STOP FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.
