# Goal
The goal of this lab is to use Fourier transformations to learn more about how to properly use them in the future.

# Background
Fourier Transformation is an integral transformation method that takes in a function and returns a new type of domain.

## Overview
For this lab, we'll be using the built-in Fourier function, numpy.fft, to calculate the Fourier transformations. We'll use various functions to get acclimated to how Fourier transformations work.

## Cosine Functions and Summed Wave
We start by creating a plot with the data of three different cosine waves over 4 seconds and another plot with the sum of the waves.
```python
t = np.linspace(0,4,100)

A = [0.5,1,0.75]
omega = [np.pi, 2*np.pi, 4*np.pi]
phi = [np.pi/2, np.pi, 3*np.pi/2]
F1 = A[0]*np.cos(omega[0]*t + phi[0])
F2 = A[1]*np.cos(omega[1]*t + phi[1])
F3 = A[2]*np.cos(omega[2]*t + phi[2])

F = F1 + F2 + F3
```

Below is the code for each of the plots.
```python
plt.figure(figsize=(10,4))

plt.subplot(1,3,1)
plt.plot(t,F1,'r-',markersize=3,label='F1(t)')
plt.xlabel('')
plt.ylabel('')
plt.legend()
plt.ylim(-2,2)

plt.subplot(1,3,2)
plt.plot(t,F2,'b-',markersize=3,label='F2(t)')
plt.xlabel('Time (s)')
plt.ylabel('')
plt.title('Original Cosine Functions')
plt.legend()
plt.ylim(-2,2)

plt.subplot(1,3,3)
plt.plot(t,F3,'g-',markersize=3,label='F3(t)')
plt.xlabel('')
plt.ylabel('')
plt.legend()
plt.ylim(-2,2)


plt.figure()
plt.title('Summed Cosine Functions')
plt.plot(t,F,'k--',markersize=3,label='F(t) = F1(t) + F2(t) + F3(t)')
plt.xlabel('Time (s)')
plt.legend()
```
This data will be used later for our Fourier Transformation.

## Fourier Transformation
After importing:
```python
from numpy.fft import fft
```

We can begin using the Fourier transformation on the summed cosine wave from the previous section. Below is the data for using the FFT function and other equations to plot a graph of the power and frequency of the cosine wave.
```python
Y = fft(F)

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX 
frequency=np.arange(int(n/2))*df

plt.figure()
plt.plot(frequency,power,'y-',markersize=3,label='')
plt.xlabel()
plt.ylabel()
plt.title()
plt.grid()
```
_The plot above is incomplete and may be completed at a later date._

## Fourier and Periodicity Analysis
Using an outsourced data file, sunspots.txt, and the !wget function, we can make a new plot of the number of sunspots per month. Below is the code for reading the data, saving the data, and plotting the data.
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
!ls

sunspots = np.loadtxt('sunspots.txt')
month = sunspots[:,0]
nspots = sunspots[:,1]

plt.figure()
plt.plot(month,nspots,'k-',markersize=3,label='Spots v Month')
plt.title('Number of Sunspots vs Months')
plt.xlabel('Months')
plt.ylabel('Number of Sunspots')
plt.legend()
```

After creating our dataset and plot, now we can use the Fourier transformation using a similar method from the previous section.
```python
N = fft(nspots)

n=len(nspots)

power = np.abs(N[1:int(n/2)])/(n/2+1)

TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX 
frequency=np.arange(int(n/2))*df

period = 1/frequency

plt.figure()
plt.plot(power,period,'r-',markersize=3,label='Power v Period')
plt.title()
plt.xlabel()
plt.ylabel()
plt.legend()
```

## Creating a Square Wave using Cosine Functions
In this section, we work to create a square wave. To do so we need to sum up multiple sine waves of varying frequencies and amplitudes.
```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

for i in range(50):
  sinfunc =

  plt.figure()
sumwave =

plt.figure()
plt.plot(t,sumwave,'',markersize=3,label='')
plt.title()
plt.legend()
```
_The data above is incomplete and may be completed at a later date._

## Analyzing the Sound of Musical Instruments
In this section, we will download some sound files of a piano and a trumpet, we then plot them both and compare the data.
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt
piano = np.loadtxt('piano.txt')
trum = np.loadtxt('trumpet.txt')

plt.figure()
plt.subplot(2,1,1)
plt.plot(trum,piano,'b-',markersize=3,label='Sound Files')
plt.xlabel('Trumpet Sound FIle')
plt.ylabel('Piano Sound File')
plt.title('Piano and Trumpet Sound File')
plt.legend()
```
_The plot above is incorrect and may be subject to change._
After plotting the data, we can then begin using the Fourier transformation function on it to determine its frequency.
```python
pia = fft(piano)
tru = fft(trum)

n=len(piano)
power = abs(piano)
TMAX = (len(piano))/44100 # max time in sec
df = 1/TMAX
freq=np.arange(int(n/2))*df

plt.figure()
plt.plot(power,freq,'g-',markersize=3,label='')
```
