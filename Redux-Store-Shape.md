```js
store = {
  session: {},
  spots: {
    // There are two slices of state within spots. This is to handle the two different routes for getting a spot.
    allSpots: {
      [spotId]: {
        spotData,
      },
      // Makes it possible to store an order in which you want your data displayed.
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
  // Have two separate slices for the different data responses you receive from your routes.
  reviews: {
    // When on a single spot, use the spot slice.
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
    // When on the user's reviews, use the user slice.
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
  // Have two separate slices for the different data responses you receive from your routes.
  bookings: {
    // When on current user's bookings, use the user slice
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
      optionalOrderedList: [],
    },
    // When on spot's bookingsm use the spot slice. There is different booking info if you are the spot owner or not
    // if current user IS NOT the spot owner
    spot: {
      [bookingId]: {
        bookingData, //only spot id and start/end dates
      },
     // if current user IS the spot owner
     spot: {
      [bookingId]: {
        Guest: {
          guestData, 
        },
        bookingData, //all bookingData if not owner in addtion to guest's user id, booking id, and createdAt/updatedAt
      },
      optionalOrderedList: [],
    },
  },
};
```
