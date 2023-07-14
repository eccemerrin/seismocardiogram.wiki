# Biomedical Signal Processing:
## 1. Introduction:
The signals are equated through data acquisition procedure which capture a signal and encode in a form suitable. Data acquisition consists of three stages: 
* transduction, 
* analog conditioning, 
* and analog-to-digital conversion.

Transduction is the conversion from one form of energy to another.Transducers are specific to each type of signal.
The analog signal conditioning, usually consists of amplifying and filtering the analog signal measured with a transducer. And finally, an analog-to-digital conversion is made with a device that transforms a continuous-time signal into a digital signal that can be represented in a computer. This process done in two stages; The first one is sampling which is conversion of analog signal into one that is only defined for **discrete times**, the amplitude of each point can take arbitrary value. The second stage is quantization which is conversion of continuous-amplitude signal into a digital signal that can only take a **finite set of values**.

If the arbitrary points in the signal are close to each other, this signal is considered as Continuous Times Series. The most popular example of continuous time series are sine waves. Also, they are important since according to Fourier Theorem, most of the signals can be represented by infinite sum of sine waves. Discrete time series, on the other hand, are defined over a set of integers, meaning they are indexed sequences. They are obtained by sampling a continuous-time signal at regular intervals
### 1.1 Aliasing:

