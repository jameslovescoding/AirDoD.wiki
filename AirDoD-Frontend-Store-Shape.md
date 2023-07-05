## Explanation

This document describes the Redux state in the Redux store inside the React frontend.

### allSpots and singleSpot

Notice there are two slices of state within spots. This is to handle your two different routes for getting a spot. Refer to your API Docs to get more information.

### optionalOrderedList

These optional ordered lists are for you to be able to store an order in which you want your data displayed. You can do this on the frontend instead of in your slice's state which is why it is optional.

### singleSpot

Notice singleSpot has more data that the allSpots slice. Review your API Docs for more information.

### spot and user under reviews

Again the idea here is two have separate slices for the different data responses you receive from your routes. For example, you could use each of these slices specifically for the component you are dealing with on the frontend. When on a single spot, use the spot slice. When on the user's reviews, use the user slice.

### spot and user under bookings

Note here that your responses can actually be different here as well.
HINT: What information should you see if you own this spot? (Refer to API Docs).

```
store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData,
      },
      optionalOrderedList: [],
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },
  reviews: {
    spot: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
  },
  bookings: {
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
      optionalOrderedList: [],
    },
    spot: {
      [bookingId]: {
        bookingData,
      },
      optionalOrderedList: [],
    },
  },
};
```