### Current issues 

1. `authorsthink_evidence_gslxgrowth` was supposed to be a column where YES and NO meant they looked at what we cared about (and did or did not find it) but it's not working that way. 
2. Relatedly `authorsthink_ALTteststatistic` would be what they actually looked at but it might be hard to pull out what they measured and what they found from that column.... maybe/maybe not

### Fixes
1. We hold steady with the plan, people who mis-entered `authorsthink_evidence_gslxgrowth` (and other columns) fix it ASAP and I scrape out the other approaches from `authorsthink_ALTteststatistic`
2. We make `authorsthink_evidence_gslxgrowth` this for whatever metrics are earlier in the file and then ADD a yes/no column for whether this was one of our allowed metric combos (any growth but must be wood or veg phen). If we do this, what goes in `authorsthink_ALTteststatistic`? Also, how much will this slow us down? 
3. Other ideas?