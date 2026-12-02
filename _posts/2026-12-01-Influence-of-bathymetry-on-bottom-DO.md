## Influence of bathymetry on bottom DO

The values for bottom DO and hence results for hypoxic area are influenced by each model's bathymetries. Salish Sea Model has a courser vertical resolution, with 10 sigma layers, while LiveOcean has 30 sigma layers and SalishSeaCast uses fixed z coordinates with a total of 40 (which Puget Sound doesn't reach deep enough to use the full extent of). To account for this difference we created a common bottom layer at the vertical resolution of SSM's bottom sigma layer, which represents the bottom 14.6% of the water column. If the water column is deeper, this bottom 14.6% layer will be thicker. This matters because we calculate a thickness-weighted mean DO over this bottom layer (using the thickness of the cell corresponding to each DO value), and so a thicker bottom layer can "dilute" very low DO values. This is shown comparing hypoxia calculated using the bottom cell DO values versus the bottom 14.6% layer for LiveOcean and SalishSeaCast:

<img width="700" src="https://github.com/user-attachments/assets/ac9a0070-12d0-474c-bcfe-c8ad3755a674" />

<img width="700" src="https://github.com/user-attachments/assets/6f6f4ae5-76c5-4974-8abb-858d92abf7d1" />

To also better understand this difference spatially, I created a side by side animation of daily bottom DO values. 

<p style="text-align:center;"><video src="https://github.com/user-attachments/assets/a56cb566-df72-456f-bc03-5dbdde209be4" controls="controls" style="max-width: 800px;"></video>
 </p>
 
<p style="text-align:center;"><video src="https://github.com/user-attachments/assets/8ba79896-3ede-44f8-866b-da52cb4bddf6" controls="controls" style="max-width: 800px;"></video>
 </p>

My concern was that the version using the bottom cell DO values could result in hypoxia in regions that aren't being picked up by the bottom 14.6% layer calculation. This arose in part because the [yearly animation](https://faculty.washington.edu/pmacc/LO/oxygen_year.html) on the LiveOcean website for 2019 displays strikingly more hypoxia than anything we've seen for 2014. Knowing this uses bottom cell values I wanted to more thoroughly compare the difference to the bottom 14.6% layer, especially wondering whether this was missing hypoxia in Whidbey basin which LiveOcean reports much less of compared to SalishSeaCast (but that seems to be lighting up in this 2019 animation). I think that this animation on the website likely uses the older LiveOcean version without burial. Using the bottom 14.6% layer rather than the bottom cell doesn't seem to make much notable difference, the greater hypoxic area in the bottom cell is explained by neighboring cells to areas that were hypoxic in the bottom 14.6% layer.

### What about bathymetry differences between models?

<img width="1000" src="https://github.com/user-attachments/assets/df829916-db05-4dd0-9e9b-32b01db64025" />

<img width="1000" src="https://github.com/user-attachments/assets/3e97de25-3c66-4748-af4d-7499dc2cf51d" />

<img width="1000" src="https://github.com/user-attachments/assets/551d7efa-4462-45b8-953c-e848f2039f37" />

Because SalishSeaCast has a z grid with greater vertical resolution, the bathymetry is able to be less "smoothed" and is much steeper, having the deepest depths while the shores are more shallow. Salish Sea Model is much smoother. Not having the constraint of sigma coordinates, SalishSeaCast bathymetry may be the closest to reality. 

We can imagine bathymetry being important to DO because of the dynamical differences it creates, as well as how it effects the calculation involved for what constitutes bottom DO. We could imagine overlaying the same DO concentration into different bathymetries and ending up with different bottom hypoxia concentrations. For the same volume of water, different bathymetries could result in different hypoxic areas. It could be useful to do hypsometric calculations, looking at volume and wetted area at each depth for the different bathymetries and comparing how they are different. We could use the total available area given each model bathymetry to normalize the hypoxic area, and present it as hypoxic area given available area. We could also think about doing something like a bottom water prism or volume flux (related to TEF). I also want to plot a distribution of depths, potentially by subbasin, for each model.

Bathymetry also impacts the effect of things like settling speed and net respiration. Deeper depths further from the surface will have more net respiration, consuming more oxygen. Salish Sea Model, being shallower, may have less remineralization in the water column as things sink out more quickly, and the bed dynamics may therefore be more impactful.

I want to look at the error in bathymetry relative to the NOAA bathymetry surveys and see whether there is a similar pattern in DO error spatially. 

### Can we detect bathymetry differences in bottom DO differences?

We expect the thickness of the bottom 14.6% layer to follow the same pattern as bathymetry, and so the areas in the models having the greatest bathymetry difference also having the potential to have bigger DO differences. One thing to test could be whether the differences in DO scale with bathymetry differences. 

Looking at LiveOcean - SSC bottom layer DO, we do see a ringed effect similar to the bathymetry difference plot in Main Basin. The bluer colors in deeper Main Basin suggest that LiveOcean has lower DO here. SalishSeaCast has deeper depths here, meaning the bottom layer could be thicker and be diluting DO resulting in LiveOcean having the more concentrated, lower DO.

Bathymetry effects in Main Basin are harder to identify in LiveOcean - SSM, where LiveOcean overall predicts lower DO than Salish Sea Model. We do see the extent to which DO is lower in LO than SSM decreasing in areas where LO is shallower. Interestingly, really shallow areas jump out where the bathymetry difference seems to matter more. In the Skagit flats and Port Susan for example, LiveOcean is shallower than SSM and has much higher DO. In this case, this seems to be the result of a dynamical difference rather than an artifact of the 14.6% layer calculation-- LiveOcean likely has more mixing resulting in higher DO than SSM in these shallower areas.

<img width="1000" src="https://github.com/user-attachments/assets/9af7eb5b-c9c3-42b9-8cbe-bf0eb2971e7d" />







