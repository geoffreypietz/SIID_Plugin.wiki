SIID

Add tile display estimated cost of waste water usage  16 hours
Tile includes positioning and behavior
Info requires estimation equation / research/ trial and error tweaks
Need tial graphic (Allison add to estimate)
STEWARD edut fuces cist associated with each utility type and have that fee added to the estimated monthly total on the summary tile 8 hours
New edit window
New edit button
New icon?
Icons/buttons positioning
Specific rules, 1 fixed for gas, 1 per meter for electric, 1 for water meters and 1 for wastewater estimation
Tiered billing for water meters 20 hours
"The STEWARD system needs to allow the user to input lot size so outdoor tiered is done correctly and allow user to input their Average Winter Consumption to determine their indoor tiers 
By the requirments this needs to be done in SIID. Will need to be able to parse commands to extract lot size and useage


Requirments:

REQ-1.01 – That is correct. We will configure a new scratchpad rule in the SIID plug-in to account for the Waste Water tile and STEWARD can pull it in just like the other meters.
 
REQ-3.01 – The display tiles will remain the same with the Monthly, Hourly & Real Time usage. There is no need to display usage per tier – only the rate for each tier inside the settings for that meter.


REQ-1.01:Add  a waste water tile 8 hours
	*1-Would need to add a scratchpad rule in SIID to store the rate and editable fixed cost*
	2- would need to do some specific math on the STEWARD side to combine this with indoor meter usage data
	3- Need icon for this tile 

REQ-2.01 - 2.05: Editable fixed costs to all meters: 10 hours
	-Add new field to the scratchpad rules
	-Add new command range to edit this field
	-In Steward add a button to edit this field
	-In Steward add logic to use this value in the summary tiles, slight differences for each meter type


Req - 3.01 - 3.02: Tiered rates for water metering 30 hours
	-Add 2 new fields to scratchpad rules (AWC and LotSize)  
	-Add 2 new commands ranges for these
	-Add way to recalculate AWC based on usage in December, January, February
	-Add way to store usage by month (To SIID?)
	-Add tiered system stuff to SIID
	-Add budget to STEWARD, Budget is related to lotsize and  each updates the other based on a known table so only need to keep one value
	-

SIID CHANGES
2.1: Add waste water tile (Establish SIId convention, allow SIID scratchpad rule to store "Fixed Cost" and allow this to be changed by json command. The useage calulation done on SIID side


STEWARD CHANGES
2.1: Add waste water tile, (just like a water meter) add way to edit fixed cost

Notes
*********************************************************************

Steward Command range:


Note rates are always positive, negation may happen in SIID scratchpad rules or in the solar panel page.
Note, querystring '+' is being messed up on linux, may need to make the switch to json
		
for all accumulators:					 float/double value
	SIID reset accumulator: 			  -1
	SIID set day of monthly reset:			   integer between 0 and 28
	SIID set rate (units per dollar):		   float between 200 and 1000 (subtract 200 round to 4 decimal places), rate range between 0 and 800
	SIID fixed cost: Between 1000 and 2000 (subtract 1000 round to 4 decmil, range from 0 to 1000) not inclusive of 1000, 
For indoor/outdoor water:
SIID Tiers (3 tiers with boundaries based on AWC or Lotsize), each tier needs an editable rate.
		Tier 1 rate between 2000 and 3000 (subtract 2000, round to 4 decmil, range 0 to 1000)
		Tier 2 rate between 3000 and 4000 (subtract 3000, round to 4 decmil, range 0 to 1000)
		Tier 3 rate between 4000 and 5000 (subtract 4000, round to 4 decmil, range 0 to 1000)
SIID AWC: Negative number less than -10 (negate, subtract 10) No hardcoded upper range
SIID LotSize: - Either AWC or LOTSIZE depending on indooor/outdoor, can use the same range for setting

In SIID these are stored as follows:
Rate is "RateValue"
Fixed Cost is "FixedCost"
Tier 1 rate is "RateTier1"
Tier 2 rate is "RateTier2"
Tier 3 rate is "RateTier3"
AWC or Lot Size is a single value "AWCOrLot", parsed in Steward depending on if its indoor water or outdoor water


TO DO:

Edit SIID to import export these new stuffs
Edit SIID so the command range is large enough

**REC 1: Add waste water tile: Just need to add usage calculation (though could do that right now in the scratchpad rule string) **

**Add fixed costs to all meters: Need to have the change cost spread through meters of the same type in STEWARD, careful that wastewater is not in the same category as water in ** 

**Tiered water Rates**
-Add Average Winter Consumption to the Edit Meter Date for indoor water (Display units as Gal/Month)
-Add Tierd rate calculation (IN SIID)
-Add Tier rate editors to the Edit Meter Data for indoor and outdoor
-Maybe add indicator to Water meter card that we are in Tier 2 rates (or something)

--Add Lot Size editable field for outdoor meter
-Add Budget, figure that nonsense out
