---
layout: project
title: Truss Design for a Simple Bridge
description: Proposed a plausible truss design for a simple pedestrian bridge along with specifications for the truss members.
technologies:
  - Paper and Pen, MATLAB
featured: True   # change to true to always show this project on your home page
image: assets/images/Screenshot 2026-11-22 171243.png
imagealt: A vehicle leaping off a bridge.
---

Summary:
I was tasked with building a simple, truss supported bridge with the following constraints:
<img src="{{ 'assets/images/Screenshot 2026-12-06 152714.png' | relative_url }}" width="600" />

This first page of work are my initial thoughts, sketches, and assumptions. I decided on this shape of truss and number of segments 
in order to simplify the number of parameters I would need to optimize for.

<img src="{{ 'assets/images/page1.jpg' | relative_url }}" width="600" />

The second page of my work consists of drawing an diagram of the system, then using the method of joints and the method of sections to analyze the truss and find the tension in each member as a function of theta, a parameter I wanted to optimize. 

<img src="{{ 'assets/images/page2.jpg' | relative_url }}" width="600" />

The third page of work is my path I took to optimize theta, the material, and the cross-sectional area, taking into account axial stress and buckling critical load.

<img src="{{ 'assets/images/page3.jpg' | relative_url }}" width="600" />

My last page is calculating the self-weight of the steel I decided to use in the bridge, my final design, and the check that the bridge does not deflect more than 25mm in the negative y direction. 

<img src="{{ 'assets/images/page4.jpg' | relative_url }}" width="600" />


``` matlab

%h = 4*tand(theta);
%lm = 4*secd(theta);
namevec = ["AB", "AC", "BC", "BD", "CD", "CE", "DE", "DF", "EF", "EG", "FG"];
nmembers = length(namevec);
gy = 7.5;
sig_all = 125*10^6;

testn = 100;
maxtvec = zeros(1,testn);
maxnames = maxtvec;
%thetatest = linspace(27, 36.5,testn);
thetatest = linspace(2, 88,testn);

for ii = 1:testn
    theta = thetatest(ii);
    maxtvec(ii) = max(gy.*[cscd(theta), cotd(theta), cscd(theta), cotd(theta), ...
        0, cotd(theta), 0, cotd(theta), cscd(theta), cotd(theta), cscd(theta)]);
end

Am = (gy*(10^3)*cscd(thetatest))/sig_all;
ltot = 38 + 64*secd(thetatest);

volsteel = Am.*ltot;
plotvol = plot(thetatest, volsteel);
ylabel 'Volume of Material (m^3)';
xlabel 'Equivalent Angles of Truss Triangle (deg)'
title 'Minimizing Cost for Truss with Height'


btestvec = linspace(.02,.05,testn);
gyvec = zeros(1,testn);
xvec = gyvec;

for ii = 1:testn
    gyvec(ii) = (btestvec(ii)^2*117.6*7860*9.81)/4;
    xvec(ii) = ((3*gyvec(ii))^(.25)*10^.75)/(1000*sqrt(pi));
end

figure(NextPlot="add")

plot(btestvec,btestvec)
hold on
plot(btestvec,xvec)
ylabel 'Side-length of Square Cross Section Adjusted For Self-Weight (m)'
xlabel 'Side-length of Square Cross Section (m)'
title 'Minimizing Cross-Sectional Area With Self-Weight'


fvec = 13.69*(10^3).*[cscd(theta), cotd(theta), cscd(theta), cotd(theta), ...
0, cotd(theta), 0, cotd(theta), cscd(theta), cotd(theta), cscd(theta)];

vfvec = [.4023, .4505, .9009, .8046, .2252, .6757, .4505, .4023, .4023, ...
    .4023, .8046];

lm = 3.572;

lengvec = [lm, 4, 4, lm, 4, 4, 4, lm, lm, lm, lm,];

youngm = 200*10^9;
Am = 1.51*10^-3;

dele = (youngm*Am)^(-1)*(sum(fvec.*vfvec.*lengvec));
```