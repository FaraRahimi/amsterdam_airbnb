# Amsterdam Airbnb Dashboard

[Open the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/fara.rahimi/viz/WheretolaunchanAirbnbcleaningstartupinAmsterdam/Dashboard)

## Question
In which three Amsterdam neighbourhoods should an Airbnb cleaning startup launch first?

## Stakeholder and decision
The founder of a startup that cleans Airbnb homes between guests. The founder will
choose three neighbourhoods to launch in, and look for the first customers and cleaners there.

## KPIs
- Active listings: listings with at least one review in the last 12 months. A recent review
  shows that the place was really rented.
- Reviews in the last 12 months: the total number of reviews in each neighbourhood. There is no
  booking data, so reviews are used as a sign of how many stays there were.
- Reviews per active listing: total reviews divided by active listings. It shows how busy a
  listing is on average.
- Multi-listing share (supporting): the share of active listings whose host has 2 or more
  listings. One such customer can bring several homes.

## Data source
Inside Airbnb, Amsterdam, snapshot 16 September 2026 (CC BY 4.0).
https://insideairbnb.com/get-the-data/

## Limitations
- The data has no bookings or nights, only reviews. Not every guest writes a review, so reviews
  can compare neighbourhoods but do not count stays.
- New listings without reviews are not counted as active.
- The data is one snapshot, so it cannot show growth.
- Some listings look more like hotels than homes. I call a listing "hotel-like" if it has more
  than 100 reviews in 12 months. This cutoff is my own choice, not an official rule. There are 90
  of these listings, with about 18% of all reviews. Without them, the top three neighbourhoods
  stay the same.

## Finding
The startup should launch first in Centrum-West, Centrum-Oost and De Baarsjes - Oud-West.

- **Proof:** these three of the 22 neighbourhoods have 48% of all reviews from the last 12 months.
  They are also next to each other, so one team can cover them.
- **Surprise:** more listings does not mean more work. De Baarsjes - Oud-West has the most active
  listings (1,169), but only 10.3 reviews per listing. Centrum-West has 894 active listings and
  23.8 reviews per listing.
- **Check:** the top three stay the same without the hotel-like listings, and also when I look at
  whole homes only.
- **Next step:** start in Centrum-West, the busiest area, and contact hosts with several listings
  first, because one customer can bring several homes.
- **Risk:** since April 2026, homes in eight areas, most of them in the centre, can be rented to
  tourists for only 15 nights a year instead of 30
  ([official decision, in Dutch](https://zoek.officielebekendmakingen.nl/gmb-2026-151001.pdf)).
  Part of this data is from before the new rule, so there may be less cleaning work there in the
  future.
