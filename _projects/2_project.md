---
layout: page
title: Contrasting the Environmental Conditions of Tropical MCSs
description: Second chapter of dissertation work 
img: assets/img/Figure2.png
importance: 2
category: work
---
This project is [published as a preprint](https://essopenarchive.org/doi/10.22541/essoar.15011363). 

__Motivation__

Environments favorable for convection are expected to become more frequent under climate change There is also evidence that in the tropics, deep convection-related precipitation extremes may increase at a super-Clausius Clapeyron scaling. Given this, it is essential to understand the connection between near-storm environments and the initiation and rainfall behavior of tropical MCSs. However, there is still uncertainty about the relationship between MCS initiation and rainfall, and its environment. For instance, which environmental variables are most important driving MCS initiation and rainfall in different seasons and different regions? What are the relevant spatial and temporal scales to consider (i.e., what does near-storm mean)?

Attempts to answer these questions have traditionally used a hybrid data method, combining MCSs tracked in observations with reanalysis environments. For example, studies including Muetzelfeldt et al. (2025) and Chen et al. (2023) identify convective environments by tracking MCSs using observational datasets, then spatiotemporally co-locate the resulting tracks with environmental conditions from ERA5. Work resulting from this method has found that key variables to initiating tropical MCS-type convection include total column water vapor, low-level relative humidity, and moisture flux convergence, and environmental factors controlling lifetime rainfall of tropical MCSs include low level specific humidity, strong upward motion, and strong deep-layer shear. 

However, such collocation assumes that MCSs in reanalysis datasets accurately reflect the spatiotemporal evolution of observed MCSs, or at least that the co-located atmospheric conditions in reanalysis datasets accurately depict the environments associated with individual observed MCSs. The results from Chapter 1 provide a novel climatological reanalysis-based MCS dataset, allowing a unique opportunity to test these assumptions using MCSs tracked in reanalysis itself. Furthermore, work from Laura Paccini has provided a dataset of tracked MCss and their derived near-storm environments over a year-long simulation period based on global storm-resolving models. This dataset was derived from simulations produced by many of the same global models that participated in DYAMOND (DYnamics of the Atmospheric general circulation Modeled On Non-hydrostatic Domains). These data allow for the comparison of the results of the observational and reanalysis-based collocation method with results from modeled convection. Given that Chapter 1 finds differences between ERA5 and observations in both MCS track-level mean characteristics and their evolution over storm lifetime, it seems possible that assumptions about consistency between ERA5 and observations may be failing, and this analysis allows for further insight into where and why. 

__Research Questions__
1. Can the spatiotemporal evolution of MCSs in reanalysis datasets accurately reflect the spatiotemporal evolution of observed MCSs? 
2. Are the atmospheric conditions associated with MCSs tracked in reanalysis datasets consistent with the atmospheric conditions associated with MCSs tracked in observations, and if not, why? 
3. Can the co-located atmospheric conditions in reanalysis datasets accurately depict the real-world environments associated with individual observed MCSs (e.g. Is the existing method for studying MCS near-storm environments valid?)

__Results__
- Results show substantial differences in the ERA5 near-storm environments at convection initiation between ERA5 and IMERG MCS datasets, which often do not spatiotemporally overlap.

 <div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/Figure1.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
     a) Gray dots show the initiation location of tropical MCSs (20˚S - 20˚N) matched between ERA5 and IMERGv7 within 1˚ and 2 hours during 2007-2020. Legend indicates the number of tracks in the dataset and percent of total. Color shading shows the annual MCS count from IMERGv7 (# per year per 1° x 1° grid cell). b) Bar plots showing the count of MCSs for 2007-2020 that initiate within 2 hours and a given distance over land (pink) and ocean (green). The right axis shows the count in percent of total IMERG MCS tracks. c) Mean distance (lines) between MCS centroids in ERA5 and IMERGv7, over land (pink) and ocean (green) plotted with respect to MCS initiation time. Shading indicates interquartile range. 
</div>

- IMERG MCSs with ERA5 environment data produce results closer to those from storm-resolving models and satellite observations.
 <div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/Figure3.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Mean a) Precipitable water, b) 850 hPa specific humidity, c) 850 hPa omega, d) 850 hPa relative humidity, e) 500 hPa specific humidity, and f) 500 hPa omega, averaged over a 200 km radius from the centroid of MCSs tracked in 2020 and plotted with respect to MCS initiation time for each of the datasets shown in the legend (numbers are counts). Mean g) rain rate, h) rain area, and i) rainfall volume in a 625 x 625 km ‘domain’ following MCS tracks in each of the datasets listed in the legend. Data is for the year 2020 and for tropical oceans only, and the ‘ordinary’ lifecycle filter following Paccini et al. (in prep) is used. Markers indicate time resolution of DYAMOND data. 
</div>
  
- Data-assimilation-related biases in ERA5 degrade the consistency between ERA5 MCSs and their near-storm environments. 






