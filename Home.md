Welcome to the DLKepler wiki!
# TPS(Transit Planet Search)
1.  **What TPS Do**  
*   Characterize noise level
*   Searches for periodic transit pulse sequences

2.  **CDPP**(VIP concept)  
Definition: The inverse signal-to-noise ratio (SNR) of a 1 ppm-deep transit of a given duration (Jenkins et al., 2010b; Christiansen et al., 2012)
e.g. : A 20 ppm CDPP at 6.5 hours indicates that a 100 ppm-deep 6.5-hour transit would be expected to produce a 5σ detection

3.   Procedure
*    Preprocessing:remove residual instrumental effects and non-transit astrophysical signatures; normalizes the baseline in each quarter; fills both intra- and inter-quarter gaps; stitches the quarterly light curves together into one single flux time series.  
*    Remove Outliers and Astrophysical Transients: 72-hour interval polynomial fitting set by AIC; 10
median absolute deviations (MAD) removal.  
*    Identify and Remove Phase-Shifting Harmonics: Autocorrelation-based short data gap fill to remove transit/eclipse cadence; Extend(over sample?) to 2-power time series--> Hanning window periodogram (background power spectral density);  median filter isolate peaks and mean filter smooth; this background PSD estimate is divided point-wise into the periodogram; fit time-domain series to remove trend.
*   