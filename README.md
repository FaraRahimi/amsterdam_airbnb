# Amsterdam Airbnb Dashboard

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