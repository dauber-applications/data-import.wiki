Truck Import Format
---


**Name** (required)  
*Update supported*  
The unique name for the truck.

**Truck Type** (required)  
*Update supported*  
The type of truck.

- Tandem Conventional
- Tandem Quad
- Tandem Super
- Tandem Triple
- Trailer Aluminum
- Trailer End Dump
- Trailer Belly Dump
- Trailer Live Bottom
- Trailer Round Bottom
- Trailer Side Dump
- Tanker
- Trailer Flatbed
- Tractor w/o Trailer

**Year** (optional)  
*Update supported*  
The year the vehicle was made.

If you supply the 'Year', the 'Make' and 'Model' must also be supplied.

**Make** (optional)  
*Update supported*  
The manufacturer name of the vehicle.

If you supply the 'Make', the 'Year' and 'Model' must also be supplied.

**Model** (optional)  
*Update supported*  
The model of the vehicle.

If you supply the 'Model', the 'Year' and 'Make' must also be supplied.

**Registration Number** (optional)  
*Update supported*  
The state or national registration number assigned to the vehicle.

**TN Capacity** (optional)  
*Update supported*  
If supplied, will specify the amount of capacity in tons that the vehicle is capable of carrying. If not specified, this value is set to an industry average for the truck type.

**CY Capacity** (optional)  
*Update supported*  
If supplied, will specify the amount of capacity in cubic yards that the vehicle is capable of carrying. If not specified, this value is set to an industry average for the truck type.

**VIN** (optional)  
*Update supported*  
The vehicle identification number.

**Materials** (optional)  
*Update supported*  
If supplied, will specify the materials that the vehicle is approved to carry. If not specified, this value will default to the materials typically carried by the truck type.

e.g. 'Base,Gravel,Sand'

- Asphalt
- Base
- Brush
- Cement
- Common Fill
- Compost
- Crushed Rock
- Demolished Asphalt
- Demolished Concrete [No Rebar]
- Demolished Concrete [With Rebar]
- Equipment
- Fly Ash
- Graded
- Gravel
- Haul Off
- Mag Lime
- Mulch
- Other
- Palletized Materials
- Reclaimed Asphalt Paving
- Recycled Concrete Aggregate
- Rip Rap [3x5]
- Rip Rap [6"+]
- Sand
- Select Fill
- Top Soil
- Trash

**Location GPS** (optional)  
*No update supported*  
If supplied, will set the initial location of the vehicle. If not specified, the trucks location will be set to the fleet headquarters location.

e.g. '(38.400082, -98.620217)'

**Fleet Assignments** (optional)  
*Update supported*  
If supplied, will specify the fleets the truck is assigned to. If not specified, this truck will automatically be assigned to the truck's owning fleet.

e.g. 'Test Fleet 1, Test Fleet 2'

**Tags** (optional)  
*Update supported*  
If supplied, will set tags on a vehicle.  
*(These values will be provided by our engineers at the time of 
integration)*

e.g. 'truck-cab-types/sleeper'