Here we are going to give a quick summary of the data we've been working on. Most of them will be from open source projects:
##  [Combined measurement of ECG, Breathing and Seismocardiograms](https://physionet.org/content/cebsdb/1.0.0/)
* 20 presumed healthy volunteers were measured.
* subjects were asked to be very still in supine position
* data was acquired using a Biopac MP36 data acquisition system 
* channels 1 and 2 of the system were devoted to measure conventional ECG ( 0.05 Hz to 150 Hz)
* channel 3 was employed to measure the respiratory signal obtained from a thoracic piezoresistive band (0.05 Hz to 10 Hz)
* channel 4 was devoted to acquire the SCG using a triaxial accelerometer ( 0.5 Hz to 100 Hz)
* we are going to refer this dataset as dataset1
* MIT Signal files (.dat) are binary files containing samples of digitized signals. These store the waveforms, but they cannot be interpreted properly without their corresponding header files. 
* MIT Header files (.hea) are short text files that describe the contents of associated signal files. 
* MIT Annotation files (.atr) are binary files containing annotations (labels that generally refer to specific samples in associated signal files). Annotation files should be read with their associated header files. If you see files in a directory called RECORDNAME.dat, or RECORDNAME.hea, any other file with the same name but different extension, for example RECORDNAME.atr, is an annotation file for that record.

## [Multichannel Seismocardiography: An Imaging Modality for Investigating Heart Vibrations](https://data.mendeley.com/datasets/scn464x7xd/2)
* measurements were conducted on 13 male subjects with mean age 27±4 years
* each subject's data contains 1 ECG, 1 respiration and 16 SCG data
* each subject's SCG data vary in length. So be careful when you perform operations on them.
* newly designed multichannel seismocardiogram equipment is used
* the vibration waves were analyzed using the sagittal axis, a single cardiac cycle and focusing on four fiducial points.
* two of the fiducial points are negative and positive peaks associated with aorta valve opening, along with peaks associated with aorta valve closing.
* we are going to refer this dataset as multichannel 

## [An Open-access Database for the Evaluation of Cardio-mechanical Signals from Patients with Valvular Heart Diseases](https://zenodo.org/record/5279448#.Yqj4Ji_OlQI)
* it includes (ECG), SCG, and GCG recordings collected from 100 patients with various conditions of valvular heart diseases, such as aortic and mitral stenosis.
* it also holds a separate excel file which contains background information about patients.
* a set of hand-corrected fiducial point annotations is provided by manually checking the results of the annotated algorithm.
* we are going to refer this dataset as diseased

### Data description:
In this dataset, we have 5 different valvular diseases. Under the Data/Raw_Recordings folder, you will see a numpy files named, **MS-t**, **MR-t**, **AS-t**, **AR-t**. These are the trimmed waveforms of patients with specified diseases. Each waveform is trimmed so that each array have the same number of points. Chosen number of points is equal to 2560 which is sampling_rate * duration in seconds.


