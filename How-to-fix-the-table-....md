# Discussing new version 
12 June 2023 meeting

1. Species_num: how particular are we about this? E.g., all species in study, or only those in GSLXgrowth tests? (e.g. vitasse)
2. For gs_satellite_start, enter NA if not satellite, yes? (YES) 
3. How many rows .... per species if results differ? TODO, can break it out if super divergent
4. How many rows .... per unique test if results differ? Especially when they end/start/duration separately. (Discuss then, read out Janneke's example)
5. for the gs_start_metric: do we use both tags if both are true - [data not found] and [not used for gsxgrowth]? TODO
6. gs_all_metrics_described: they didn't end up using the start of season metric but they fully described their methods. There were no details on the start of season data so I put "yes - they fully describe the metrics used but then they don't share the start of season data or include it in the gsl metric" - is that correct? .. Yes! That is correct, report based on teh metrics tehy used. TODO
7. `gs_start_metric` and `gs_end_metric` and `gs_metric_used` ... I was thinking that I would like to flip this and have `gs_start_metric` and `gs_end_metric` be what you are ABOUT to report on (add back in starttoend vs suitabledays???) and then make `gs_metric_used` become `gs_metric_notused` and you can add info there. My issue with the new approach of `gs_metric_used` is **that everyone has to follow it exactly**, otherwise a ton of the most important info will get entered there in a super (for me) messy way. 


# Our biggest problems
## Current issues 

1. `authorsthink_evidence_gslxgrowth` was supposed to be a column where YES and NO meant they looked at what we cared about (and did or did not find it) but it's not working that way. 
2. Relatedly `authorsthink_ALTteststatistic` would be what they actually looked at but it might be hard to pull out what they measured and what they found from that column.... maybe/maybe not

## Fixes
1. We hold steady with the plan, people who mis-entered `authorsthink_evidence_gslxgrowth` (and other columns) fix it ASAP and I scrape out the other approaches from `authorsthink_ALTteststatistic`
2. We make `authorsthink_evidence_gslxgrowth` this for whatever metrics are earlier in the file and then ADD a yes/no column for whether this was one of our allowed metric combos (any growth but must be wood or veg phen). If we do this, what goes in `authorsthink_ALTteststatistic`? Also, how much will this slow us down? 
3. Other ideas?

# Other stuff
I simplified growth from all this:
```
> unique(sort(d$growth_metric)) 
 [1] ""                                                                                                                      
 [2] "annual core"                                                                                                           
 [3] "annual core (simulated to intraannual)"                                                                                
 [4] "biomass"                                                                                                               
 [5] "carbon flux"                                                                                                           
 [6] "carbon fluxes"                                                                                                         
 [7] "cell production (number of cells)"                                                                                     
 [8] "chlorophyll content"                                                                                                   
 [9] "circumference at breast height"                                                                                        
[10] "CO2 assimilation (GPP)"                                                                                                
[11] "dendrometer"                                                                                                           
[12] "dendrometer diameter"                                                                                                  
[13] "dendrometer diameter AND intra-annual core (xylogeneis)"                                                               
[14] "growth anomalies (e.g. Spring frost ring, late frost ring, wood density fluctuations, etc.)"                           
[15] "height"                                                                                                                
[16] "height,  root:shoot ratio"                                                                                             
[17] "intra-annual core (xylogeneis)"                                                                                        
[18] "intra-annual core (xylogenesis)\xa0"                                                                                   
[19] "intra-annual cores (xylogenesis)"                                                                                      
[20] "intraannual cores (xylogenesis)"                                                                                       
[21] "LMA"                                                                                                                   
[22] "modelled carbon uptake (SPAC); as well as components of photosynthesis that went into (A_tot) and stomatal conductance"
[23] "NDVI/greenness and GPP (gross primary productivity) from MODIS"                                                        
[24] "NEP (net ecosystem production, calculated from flux towers)"                                                           
[25] "not measured"                                                                                                          
[26] "NPP"                                                                                                                   
[27] "NPP (from InTEC - integrated terrestrial ecosystem carbon budget)"                                                     
[28] "photosynthesis"                                                                                                        
[29] "photosynthesis (from daily photosynthesis calculated from the LPJ and P models, summed per month)"                     
[30] "photosynthesis (leaf and plant-level growing-season)"                                                                  
[31] "photosynthesis (total growing-season net daytime photosynthesis, modelled)"                                            
[32] "photosynthesis rate; measured at leaf- and plant-level)\"\""                                                           
[33] "photosynthesis- leaf chlorophyll  from SPAD meter"                                                                     
[34] "photosynthetic rate (Amax)"                                                                                            
[35] "productivity (in terms of both NEP and gross ecosystem photosynthesis, GEP)"                                           
[36] "root:shoot ratio"                                                                                                      
[37] "stem density; proportion flowering; proportion fruiting"                                                               
[38] "stomatal conductance"                                                                                                  
[39] "water-use efficiencty"    
```

To this: 
```                                                                                             
> unique(sort(d$growth))
 [1] ""                                                                                            "annual core"                                                                                
 [3] "annual core (simulated to intraannual)"                                                      "biomass"                                                                                    
 [5] "cell production (number of cells)"                                                           "chlorophyll content"                                                                        
 [7] "CO2 assimilation (GPP)"                                                                      "dendrometer/circumference"                                                                  
 [9] "ecosystem fluxes"                                                                            "growth anomalies (e.g. Spring frost ring, late frost ring, wood density fluctuations, etc.)"
[11] "height"                                                                                      "intra-annual core"                                                                          
[13] "LMA"                                                                                         "NDVI/greenness and GPP (gross primary productivity) from MODIS"                             
[15] "not measured"                                                                                "NPP"                                                                                        
[17] "photosynthesis"                                                                              "root:shoot ratio"                                                                           
[19] "stem density"                                                                                "stomatal conductance"                                                                       
[21] "water-use efficiencty"  

```

Can I simplify it more?