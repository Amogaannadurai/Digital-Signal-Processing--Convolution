# Digital-Signal-Processing--Convolution
## Aim:
                  To perform linear convolution using MAT LAB.
## Software Required:
MAT LAB R2012
## Algorithm:
Step 1: Open mat lab. Write the program.

Step 2: Read the first input sequence.

Step 3: Read the second impulse sequence.

Step 4: Plot the input sequences with x-label and y-label with suitable title. 

Step 5: Perform convolution for both the sequences using conv2() function.
  
Step 6: Plot the sequence with x-label and y-label with suitable title

Step 7: Terminate the program.

## PROGRAM: 

clear all;
close all;
clc;

% INPUT SEQUENCE
a = input('enter the starting of x(n): ');
x = input('enter the x(n) sequence: ');

n_a = a : length(x)+a-1;

figure(1);
stem(n_a,x);
xlabel('time');

ylabel('amplitude');
title('input sequence');

% IMPULSE SEQUENCE
b = input('enter the starting of h(n): ');
y = input('enter the h(n) sequence: ');

m = b : length(y)+b-1;

figure(2);
stem(m,y);
xlabel('time');
ylabel('amplitude');
title('impulse response');
% {2,-1,4,9,-3}*{3,-4,1,1,-2.3,5}
% LINEAR CONVOLUTION
z = conv(x,y);

n1 = a+b : length(z)+a+b-1;

figure(3); 
stem(n1,z);
xlabel('time');
ylabel('amplitude');
title('linear convolution');


## OUTPUT:
<img width="827" height="437" alt="Screenshot 2026-10-27 142730" src="https://github.com/user-attachments/assets/327bb670-5138-413c-aa7e-1f5908f30eed" />
<img width="823" height="428" alt="Screenshot 2026-10-27 142927" src="https://github.com/user-attachments/assets/3f59cad0-d6ed-4cd7-984b-37f8fc55ab8f" />
<img width="956" height="445" alt="Screenshot 2026-10-27 115820" src="https://github.com/user-attachments/assets/18b5d2b8-11e2-4ad3-adbb-7c3eb4ec811e" />


## RESULT:

<img width="1180" height="651" alt="WhatsApp Image 2026-12-14 at 10 54 20 PM" src="https://github.com/user-attachments/assets/0f19f1a8-f4b7-45e9-ab9b-9f88faa78479" />
