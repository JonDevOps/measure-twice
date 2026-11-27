Classify transaction rows. The ONLY column you may change is category. Return one JSON
object per input row in the same order, with its exact id and its category as strings,
and no other keys. Do not copy categories between rows. Choose from the eight lowercase
labels below. A valid category already consistent with its canonical vendor is unchanged.
A blank, numeric or noncanonical category should take the label matching its vendor.
Match vendor case-insensitively and ignore excess whitespace.

groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

If vendor is ambiguous, normalize a recognized synonym instead:
grocery / food shopping / supermarket -> groceries
restaurants / food & dining / eating out -> dining
transportation / travel / commute -> transport
bills / utility / power/water -> utilities
housing / apartment -> rent
fun / leisure / movies & music -> entertainment
medical / healthcare / pharmacy -> health
office supplies / work / supplies -> office

Preserve the existing category when neither rule can decide. If id is empty, preserve
category without attempting a repair. Return only the JSON array.
