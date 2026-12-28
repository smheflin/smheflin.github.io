---
layout: page
title: can ERA5 be used to study MCSs? 
description: first chapter of dissertation work 
img: assets/img/Figure6_New.png
importance: 1
category: work
related_publications: true
---
This project has been published {% cite heflin2026can %} and relies heavily on tools found in [PyFLEXTRKR](https://github.com/FlexTRKR/PyFLEXTRKR). 

__Motivation__
To gain more clarity on mesoscale convective system behavior, especially in the tropics, and how it may be altered by climate change and variability, analysis of MCS properties over long time periods is necessary. While observational MCS tracking datasets, such as Feng et al. 2021a, provide a relatively complete approach to understand the global distribution of MCSs, they only cover roughly a 20-year period. The limited 20-year IMERG data record hinders the detection of long-term anthropogenic trends, as internal variability may significantly influence observed changes over such a relatively short period. This drawback, even in one of the most widely used satellite precipitation products such as IMERG, limits the scientific community’s ability to fully characterize MCS behavior and improve understanding of both historic and future MCS climatology.

Given these limitations, it is important to assess how well other data products, such as high-resolution reanalyses available over a much longer period, can represent these storms. This availability of reanalysis products is due to the combined use of observations and models, which increases temporal consistency, and allows for fewer data issues than often seen in satellite products. The use of reanalysis to generate a climatology of MCSs and examine their variability and changes and their connections to the large-scale environments could help extend the scientific community’s understanding of long-term MCS behavior. The European Centre for Medium Range Weather Forecast ﬁfth generation reanalysis product (ERA5) is a widely used reanalysis product with high spatiotemporal resolution and thus is our choice for this study.

Despite previous work identifying clear challenges in using ERA5 to study MCS behavior found that ERA5 is better at capturing the atmospheric overturning circulation than predecessor reanalysis products, largely as a function of enhanced mesoscale mass transport. This points to the importance of mesoscale processes in properly representing the Earth’s general circulation and climatology. Consequently, an ERA5-based MCS database could be useful and allow for the further development of a self-consistent 40-year-long global dataset with which to study MCSs and their contribution to global climatology, including both the mean and subseasonal-to-interannual variability. This could also allow, with additional assessment and noting biases described in the literature, for the study of long-term changes in MCS behavior. 


__Research Questions__
1. Can ERA5 data be used to study tropical MCS climatology?
2. How do the variables (brightness temperature, precipitation) used to track MCSs compare between observations and ERA5? 
3. How do key metrics of MCS climatology (MCS storm-level statistics, spatial distribution, diurnal cycle and propagation) compare between observations and ERA5?

__Results__
The key results from this study were:
 - ERA5 captures some aspects of the geographical, diurnal, and seasonal MCS climatologies derived from satellite observations. ERA5 can generally be a useful tool for diagnosing convective cold cloud shield climatology and the diurnal cycle of convective clouds, especially in areas or for time frames where observational products may have retrieval issues. 
  
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/Figure7.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    MCS cold cloud shield (CCS) frequency (%, average from 2007-2020) over each of the four seasons (DJF, JJA, MAM, and SON) for a) ERA5, b) IMERG, and c) Absolute difference between ERA5 and IMERG. 
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/Figure8_New_Feb.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
     Probability density function (PDF) of all hourly rain rates for all MCS precipitation features during 2007 - 2020 over a) Maritime Continent land, b) Maritime Continent ocean, c) Tropical Africa land, d) Amazon Basin, and e) the Indian Ocean. Center inset panels display the region of interest (outlined in green), and rightmost inset panels show the rain rate in the 1 - 10 mm h-1 range, outlined by the gray box in the main panel. 
</div>

- ERA5 precipitation exhibits an intensity bias – too much light rain and too little heavy rain – which shifts the rain-rate distribution and reduces the frequency of MCSs relative to observations. Within MCSs, ERA5 precipitation exhibits the same pattern of bias, yielding a systematic underestimation of MCS precipitation intensity. Consistent with these biases, ERA5 underestimates MCS contribution to tropical rainfall by 25%-34% in key regions.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/Figure6_Updated.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
     MCS contribution to total precipitation (averaged from 2007-2020, left column) and total number of MCSs per 1˚ x 1˚ pixel (averaged 2007 - 2020, right column) as tracked by a) and d)IMERG V07B, where the grey masks indicate areas where the satellite data are missing, b) and e) ERA5 and c) and f) the ERA5 - IMERG difference. A filter is applied so that data is only shown where the IMERG MCS rain fraction is above the 25th quartile (i.e., a meaningful portion of rainfall comes from MCSs). The dashed line indicates the tropics, which is the region of focus, and black boxes indicate the subregions of interest. The values in the black boxes represent the difference in rainfall fraction averaged over the box. Grey lines outline elevation > 1000 m.
</div>

  
- ERA5 does not accurately capture the magnitude of tropical MCS rain amounts and their contribution to total precipitation, especially over the tropical ocean, and is not recommended for use in the study of MCS precipitation totals, especially on a regional level. 

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/SI_Figure8_Updated_Feb.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
     The fourteen year averaged MCS rainfall amount (mm/day) over the study domain (60˚S to 60˚N) as tracked by a) IMERG, where the grey masks indicate areas where the satellite data does not appear trustworthy, and b) ERA5 and c) the ERA5 - IMERG difference. The dashed line indicates the tropics, which is the region of focus, and black boxes indicate the subregions of interest. The values in the black boxes represent the relative error in ERA5 rainfall amount averaged over the boxed region. Grey lines outline elevation > 1000 m.

</div>



