# General Comment 
**For both deterministic (scenarios) and probabilistic pages, the list of indicators that should be provided on RiskProfiler is [here](https://github.com/OpenDRR/riskprofiler/wiki/Indicator-Meeting-NRCan-Hab7,-22-Sep-2021#new-ones) and the description of data available to pull through the APIs is [here](https://github.com/OpenDRR/riskprofiler/wiki/Layer-Guide).**

# Scenarios page

**1. How do we get the markers?**

   From the API's: https://api.stage.riskprofiler.ca and/or https://geo-api.stage.riskprofiler.ca

**2. Where do we get the basic details of each scenario (description, magnitude, deaths, dollars, damaged buildings) ?**

   From https://opendrr.github.io/earthquake-scenarios/en/ and from the API's: https://api.stage.riskprofiler.ca and/or https://geo-api.stage.riskprofiler.ca

**3. What are the indicators? Are they different for each scenario? How does the map change based on indicators etc.?**

   See: https://github.com/OpenDRR/earthquake-scenarios/releases/download/v1.0/dsra_attributes_en.xlsx

   _TH note: I think indicators is our word for what you're calling markers. Basically, they're the variables we are measuring/modelling. Number of deaths, for example, would be an indicator. The indicators themselves don't change between scenarios but the values of them do. The map changes somewhat because some variables are points in a grid and some are aggregated up to census geometry polygons. Also as the values change, the colors and legends will change, of course._

**4. Where do we get the data to populate the charts?**

   From the API's: https://api.stage.riskprofiler.ca and/or https://geo-api.stage.riskprofiler.ca

**5. How do we account for the retrofit on/off toggle?**

   _TH note: Anything marked 'b0' is a 'baseline' measurement, meaning there has been no retrofit. Anything marked 'r1' is a retrofitted measurement. Therefore the retrofit on/off toggle should swap between the same set of indicators for b0 and r1. For example, if a user is looking at a map of the number of red-tagged buildings (completely damaged buildings) they will default to the baseline view (sDt_Complete_b0) but be able to toggle to the same map for a retrofitted scenario (sDt_Complete_r1)._

# Risks page

1. What are the different indicators and where does their data come from to populate the chloropleths?

    _TH note: Data comes from same place (api's referenced above), and the description/list of required indicators are the same (Layer Guide and Sep 22 meeting) -- but for the 'probabilistic' risks or 'PSRA'. Note that the scenarios are also risks, but they're referred to as 'deterministic' or 'DSRA'._

2. Where does the data come from to rank every shape on the map?

    _TH note: Phil LeSueur is working on adding a couple new indicators to address this part. Rather than ranking them directly by 500 year loss we're going to give them a risk index score and then put them in percentile bins. So, for example, city X might be in the top 2% of riskiest cities in Canada for earthquakes. <-- subject to less awkward wording._

3. Where do we get the data for the probability charts on the shape detail screen?

    _TH note: Can you link to exactly which probability charts? It'll still be those same probabilistic indicators we've already mentioned, but I'm guessing you're needing help translating between the descriptions in the wireframes and the exact indicators you can pull using API. For this you can use the [Layer Guide](https://github.com/OpenDRR/riskprofiler/wiki/Layer-Guide) and [Sep 22 meeting notes](https://github.com/OpenDRR/riskprofiler/wiki/Indicator-Meeting-NRCan-Hab7,-22-Sep-2021#new-ones)._
