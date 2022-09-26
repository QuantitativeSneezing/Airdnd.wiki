States for Airdnd in redux:  
```
singleSpot: {
  SpotImages: [{…}],
address: string,
average: float,
city: string ,
country: string,
createdAt: dateTime,
description: String,
id: int,
lat: float,
lng: float,
name: string,
ownerId: int,
price: int,
reviews: {reviews: Array}
state: string
  },




  // This slice of state can be used for a single spot component of some sort.
  spotReviews: {
    [reviewId]: {
      reviewData,
      User: {
        userData,
      },
      ReviewImages: [imagesData],
    },
    optionalOrderedList: [],
  },
  // While this slice of state can be used for a component showing all of the user's own reviews.
  // Note the difference between the two data structures and make changes according to your API Docs.



  userReviews: {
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
  },
  // HINT: This may have different response structures based on a certain criteria. (Check your API Docs!)
  spotBookings: {
    [bookingId]: {
      bookingData,
    },
    optionalOrderedList: [],
  },



  userBookings: {
    [bookingId]: {
      bookingData,
      Spot: {
        spotData,
      },
    },
    optionalOrderedList: [],
  },
};
```