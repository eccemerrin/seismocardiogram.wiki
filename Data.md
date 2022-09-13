# [An Open-access Database for the Evaluation of Cardio-mechanical Signals from Patients with Valvular Heart Diseases](https://zenodo.org/record/5279448#.Yqj4Ji_OlQI)
## Data description:
In this dataset, we have 5 different valvular diseases. Under the Data/Raw_Recordings folder, you will find bunch of UP-XX-Raw.csv and CP-XX-Raw.csv files.
* The database consists of 100 patients in total from the United States and China. 
* it also holds a separate excel file which contains background information about patients.
* we are going to refer this dataset as diseased-dataset
* The age of the subjects ranges from 29 to 97years old, with an average of 68years and a standard deviation of 14years.
* The subjects’ heights vary from 139.7 to 186.0cm, with 165cm on average and 9cm on standard deviation. 
* The weights range from 44 to 118kg, showing an average of 69kg and a standard deviation of 13kg. 
* Dataset is  balanced between the genders, with 41% female and 59% male.
* Among all subjects in the database, 39 have moderate or greater AS, 28 are diagnosed with AR, 23 have MS, 51 reported with MR, and 40 have TR. 
* Most of the subjects are labeled with more than one VHD

* UP-XX-Raw.csv files comes from United States. Data from this dataset, XX ranges from 01 to 30 and represents the deidentified ID of the patient.

* CP-XX-Raw.csv files comes from  China. Data from this dataset, XX ranges from 01 to 70 and represents the deidentified ID of the patient.

Apart from UP and CP files you will see **SCG_x**, **SCG_y**, and **SCG_z** files. Those are SCG values taken from UP and CP files using [this](https://github.com/eccemerrin/seismocardiogram/blob/main/Notebooks/diseased/read%20and%20save%20.csv%20files.ipynb) notebook.

**tr_z**, **tr_y** and **tr_x** are trace, an ObsPy object, versions of SCG_x, SCG_y, and SCG_z. We created those traces with [this](https://github.com/eccemerrin/seismocardiogram/blob/main/Notebooks/diseased/save%20as%20trace.ipynb)notebook.

You will see a numpy files named, **MS-t**, **MR-t**, **AS-t**, **AR-t**. These are the trimmed waveforms of patients with specified diseases. Each waveform is trimmed so that each array have the same number of points. Chosen number of points is equal to 2560 (which corresponds to 10 second long data)  which is sampling_rate * duration in seconds.

Then there is **trimmed_t_ms**, **trimmed_t_mr**, **trimmed_t_as** and **trimmed_t_ar** files. Those are trace versions of MS-t, MR-t, AR-t, and AS-t. 

**MR-60second**, **MS-60second**, **AR-60second** and **AS-60second** 60 second version of 10 second version.

Lastly there is **ms_lvl_X**, **mr_lvl_X**, **as_lvl_X**, and **ar_lvl_X** npy files. Those are wavelet coefficients for each level. I have extracted each levels wavelet coefficients with the last section of [this](https://github.com/eccemerrin/seismocardiogram/blob/main/Notebooks/diseased/csv%20creator-wavelet%20coeff.ipynb) notebook.


Summary of abbreviations:
* aortic valve stenosis (AS), 
* aortic valve regurgitation (AR), 
* mitral valve stenosis (MS),
* mitral valve regurgitation (MR), and 
* tricuspid valve regurgitation (TR)
