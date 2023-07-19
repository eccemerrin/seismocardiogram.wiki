# Biomedical Signal Processing:
## 1. Introduction:
The signals are gathered through data acquisition procedure which capture a signal and encode in a suitable form. Data acquisition consists of three stages: 
* transduction, 
* analog conditioning, 
* and analog-to-digital conversion.

Transduction is the conversion from one form of energy to another.Transducers are specific to each type of signal.
The analog signal conditioning, usually consists of amplifying and filtering the analog signal measured with a transducer. And finally, an analog-to-digital conversion is made with a device that transforms a continuous-time signal into a digital signal that can be represented in a computer. This process done in two stages;
* The first one is sampling which is conversion of analog signal into one that is only defined for **discrete times**, the amplitude of each point can take arbitrary value. 
* The second stage is quantization which is conversion of continuous-amplitude signal into a digital signal that can only take a **finite set of values**.

If the arbitrary points in the signal are close to each other, this signal is considered as Continuous Times Series. The most popular example of continuous time series are sine waves. They are also important since according to Fourier Theorem, most of the signals can be represented by infinite sum of sine waves. This means that we can use series of sine waves to represent our original signal.  Discrete time series, on the other hand, are defined over a set of integers, meaning they are indexed sequences. They are obtained by sampling a continuous-time signal at regular intervals.

### 1.1 Signal types:
#### 1.1.1 Random Signal:
For a signal to be a random, it shouldn't be predicted beforehand and there are tests for checking whether a signal is random. For example, in one of the test, If the number of turning points is larger than the
$2 \times \frac{N-2}{3} $, then the signal is random.
#### 1.1.2 Stationary Signal:
Signal does not change in time. Meaning, the statistic of signal is nor changing over time. Since there is no variation, there is no useful information. If all the moments are time invariance then this signal is strict sense stationary. If only the first and second order moments (mean and variance) are time invariant, then this signal is weak sense stationary. If the signal does not change over a small period of time, then this signal is Quasi-stationary signal.

### 1.2. Noise:

### 1.2 Aliasing:


After single acquisition, we perform signal processing. This procedure generally include two substages, artifact removal and segment and event detection.

## 2 Signal Processing:
### 2.1 Artifact Removal:
##### 2.1.1. Case Study: Noise in ECG
##### Possible causes of noise in ECG:
* Motion artifacts
* High Frequency EM sources
* Power line operating around 50 - 60 hz 

We need to remove those before processing the signal. We can remove them from the signal in many ways. First lets start with "Time Domain Filtering"
#### 2.1.2 Time Domain Filtering:
##### 2.1.2.1 Moving Average Filters:
* It can work with single signal.
* Much more suitable for real time filtering.
* This is Finite Impulse Response filter. Meaning there is no recursion or feedback.Thus, inherently stable.
* Output depends on present and past a few samples.

#### 2.1.3 Frequency Domain Filtering:
* Used when there is a periodic artifact.
* Notch Filter:
> * It will have a zero at some particular frequency like to avoid the signal resulted in due to power line.
> * The angle of zeros can be found using this formula $\omega_{0} =\pm2\pi\frac{f_0}{f_s}$ , where $f_0$ is the frequency we want to eliminate and $f_s$ is the sampling frequency.
> * The location of zeros can be found using this formula z1, z2 $= cos(\omega_0) \pm i sin(\omega_0)$ 
* Comb Filter:
> * It is used if we have multiple harmonics. It has zeros in multiple locations.

#### 2.1.4 Optimal Characteristics of Filters:
When there is an overlap between the signal and the noise, we use optimal filters. 

Wiener filter is one of the optimal filters. In wiener filtering we try to minimize the error between the desired signal and constructed signal ? . Our objective function is mean squared error. It is a function of weights. Here the objective function is quadratic, meaning it has a global minimum. We can find that global minima by $\frac{d}{dw}J = 0 $ Then, solving this we arrive to the Wiener-Hopf Equation. As a result the optimal weight is;
* $w_o = \phi^{-1} \theta $
Then the minimum objective function becomes;
* $J_{min} = \sigma_d^2 - \theta^{T} \phi^{-1} \theta$




## 2. Methods:
In many signal processing experiments, unless the mean has some important property, we remove mean from signal before applying any function.
### 2.1 Autocorrelation:
### 2.2 CrossCorrelation:
### 2.3 Covariance:




