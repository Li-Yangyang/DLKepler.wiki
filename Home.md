Welcome to the DLKepler wiki!
# TPS(Transit Planet Search)
1.  **What TPS Do**  
*   Characterize noise level
*   Searches for periodic transit pulse sequences: traditional algorithm: **content with outliers, highly variable stars such as flare stars and giant stars, radiation-induced transients, and instrumental effects such as rolling bands** 

2.  **CDPP**(VIP concept)  
Definition: The inverse signal-to-noise ratio (SNR) of a 1 ppm-deep transit of a given duration (Jenkins et al., 2010b; Christiansen et al., 2012)
e.g. : A 20 ppm CDPP at 6.5 hours indicates that a 100 ppm-deep 6.5-hour transit would be expected to produce a 5σ detection

3.   Procedure
*    Preprocessing:remove residual instrumental effects and non-transit astrophysical signatures; normalizes the baseline in each quarter; fills both intra- and inter-quarter gaps; stitches the quarterly light curves together into one single flux time series.  
*    Remove Outliers and Astrophysical Transients: 
     * 72-hour interval polynomial fitting, the order of polynomial is set by AIC; 
     * 10　median absolute deviations (MAD) removal.  

*    Identify and Remove Phase-Shifting Harmonics: Autocorrelation-based short data gap fill to remove transit/eclipse cadence; Extend(over sample?) to 2-power time series--> Hanning window periodogram (background power spectral density);  median filter isolate peaks and mean filter smooth; this background PSD estimate is divided point-wise into the periodogram; fit time-domain series to remove trend.
*   Edge Detrending of Contiguous Blocks of Flight Data: Fitting formula: ![equation](http://latex.codecogs.com/gif.latex?y%20%3D%20P%20_%7B1%7De%5E%7B-x/P_%7B2%7D%7D&plus;P_%7B3%7Dx%20&plus;P_%7B4%7D&plus;P_%7B5%7De%5E%7B%28x-1%29/P_%7B6%7D%7D)
    * normalization
    * long gap filling: not quite understand...(Handbook P247)
4.   **Generate Single Event Statistics(SES) and CDPP**  
a.  Tool--wavelet matched filter
*  Our difficulty: how to handle with non-white noise
*  Pre-whitening filter: to processes a time series (or some other data sequence) to make it behave statistically like white noise. Here, Daubechies'12-tap wavelets filter.
*  **Principle**:  
   * "TPS constantly measures the “loudness” of the signal in each bandpass and then dials the gain for that channel so that the resulting noise power is approximately flat across the entire spectrum. Flattening the power spectrum transforms the detection problem for colored noise into a simple one for white Gaussian noise (WGN) (also distorts transit waveforms in the flux time series).  TPS correlates the trial transit pulse with the input flux time series in the whitened domain, accounting for the distortion resulting from the pre-whitening process."  
W{x(n)} = {x1(n), x2(n),...,xM(n)}, where xi(n) = hi(n)*x(n), hi is impulse response in each filter, hi = Hi(w){x(n)}(a wavelet transform).  
   ![TPSflowchart](https://github.com/Li-Yangyang/Markdown-Resources/blob/master/DLKepler/TPSflow.png)
   *  Estimate noise in each bandpass: 7*duration moving variance analysis window:
![bandpassnoise](https://github.com/Li-Yangyang/Markdown-Resources/blob/master/DLKepler/bandpassnoiseest.png)  
And the detection statistics(which is our noise term?) is:  
![ccfdetection](https://github.com/Li-Yangyang/Markdown-Resources/blob/master/DLKepler/ccfdata.png)
![ses(noise)](https://github.com/Li-Yangyang/Markdown-Resources/blob/master/DLKepler/ses.png)  
If  the  data  were  WGN  then  the result could be obtained by simply convolving the transit pulse with the flux time series. Thus, if xi(n) = si(n), (D(n))^0.5 is is the expected SNR of the reference transit in the data as a function of time.(Just compare with the definition of snr?)