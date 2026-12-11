### Notes

## Glossary

EPSG:4326 is the WGS 84 geographic coordinate system used for latitude/longitude coordinates in degrees. It is commonly used for GPS-style global location data (horizontal component of a 3D system) across the world. While there are more specific systems that could be used for this region of the globe, this coordinate system works broadly with my data, so I will apply it.

## Key Findings

1. Number of unique businesses (2020-present): 19508
    a. This number was found by searching the unique license numbers after filtering for the present decade
    b. 100 businesses had "0.0" As their license ID and were removed, giving the 19508 number
2. Area versus Unique Businesses
    a. Based on the GeoJson area values, it appears that Near North Side accounts for 1.5% of the total included area, yet 12.9% of Unique Businesses as well as 12.6% of the total inspections from 2020 to present, this provides an interesting area of investigation to follow: What is the population density relative to the number of unique businesses?
2. Why are most of the businesses in Near North Side
    a. Skyscrapers! Buildings are denser and taller in near north side. Take where I work, Northwestern Memorial Hospital. It is a hospital that spans ~4 blocks, 6 if you include Lurie Children's and Prentice Women's hospitals. However, these buildings are 14+ stories tall. Inside this complex there are 3 starbucks, 2 panera breads, a dunkin donuts, and approximately 10-12 other restaurants/cafes. The density of businesses is so much greater, and across multiple floors.


## Figures

1. Business_by_Inspection_Count
    a. Histogram depicting the number of businesses that are inspected at various counts. This graph shows how many of the businesses are being inspected at each level within the time period of 7 years
    b. It is noteable that many many businesses only hold one record, which requires description, as even a risk 3 business requires 1 inspection per 2 years, which would require a minimum inspection count of 3 across this period. It is possible to have the licensing inspection be the only inspection if the business was only started within the last 1-2 years, however there is a case within the 1's that had it's inspection in 2020 for licensing, and no records exist for it after, even when searching by address instead of by license number (in the event of a transcription error).
    c. If time permits, this is an interesting rabbit hole to follow, setting aside a file containing single-inspection businesses and seeing how many of them belong to businesses without any followups.

## Relevant Information

1. Inspection Frequency (Reference 1)
    a. Risk 1 are inspected twice per year
    b. Risk 2 are inspected once per year
    c. Risk 3 are inspected every other year
2. MED_RENT
    median rent of a neighborhood


## Amusements

1. Facility Types
    a. Blockbuster video included as a facility type
    b. Rehab center
    c. Paleteria (ice cream cart)
    d. Mobile Frozen Desserts Vendor
    e. Frozen Dessert Pushcart
    f. Mobile Food Desserts Vendor
2. The Worst restaurant - Popeye's at 1959 W Howard St, Chicago, IL 60626
    a. Maximum inspections at 37 from Jan 1 2020 to Dec 1 2026, or almost 7 Years
        1. Approx 5 inspections/year
        2. Risk 1 establishment, so only requires 2 per year
    b. Inspection Types
        1. Complaint Re-Inspection  14
        2. Complaint               9
        3. Short Form Complaint   7
        4. Canvass Re-Inspection   4
        5. Canvass                  2
        6. Recent Inspection       1

## Curiosities

1. Facility Types
    a. Golden Diner
        1. A Golden Diner is a city program targeting seniors (age 60+)
        2. Excluded from analysis as it is not generally available
    b. MFP
        1. Mobile Food Providor (food truck)
2. The "Best" Restaurant
    a. It's odd to me that there are so many businesses that do not have repeat inspections. Obviously if a business was incorporated within the past year or two, it is possible that there could be businesses that have only one inspection record, being their licensing inspection. However, when investigating License $ 2698463 for Werewolf Coffee, it showed that their only inspection was in 2020 for licensing, and there are no additional records for a business at this address. I looked them up on google maps, and they do appear to still be present doing business, as there was a note from the business owner stating that the shop would be closed 11/26/2026 for thanksgiving. 
    b. Okay I did look into this one, and it turns out that the businesses can switch licenses. Very strange, but what I found was that after searching by DBA Name, there were multiple records for Werewolf Coffee. Why did it only show up with one? Because the license changed. When I was digging for addresses, it appears that the address for the subsequent inspections was the same, except it had a trailing ' ', which meant when I was looking for a new record at that address, there wasn't one. I added a step to preprocessing to handle this where I simply stripped empty characters. Unfortunately, this wouldn't be a terribly fruitful endeavor, as searching by address wouldn't be useful because of curiosity 3
3. Shared Addresses
    a. There are 1255 businesses registered to 11601 W TOUHY AVE (results[results['Address'] == "11601 W TOUHY AVE"]). Why is this? I have speculation but I'm unclear. The address itself falls within area 76, O'Hare. What is likely is that all of the businesses in the O'hare airport are registered to this address, and therefore would occupy the same "location". The only thing about this is that this location is closer to Niles than actually being in O'Hare, so warrants further exploration. I will add a quick comment that upon searching one of these businesses "MCDONALD'S (T3-H9)" it appears to be including the location within O'Hare, terminal 3, gate H9. Upon searching this name in google maps, my suspicion was confirmed.
    b. There are 340 businesses registered to 5700 S CICERO AVE. This one seems a bit more straightforward, as this address is Midway terminal parking

## References
1. https://311.chicago.gov/s/article/Learn-about-restaurant-inspections?language=en_US