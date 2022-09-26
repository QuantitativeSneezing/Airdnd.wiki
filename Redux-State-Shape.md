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
      review : String,
      Stars : int
      User: {
        id, username, firstName,lastName
      },
      ReviewImages: [imagesData],
    },
    optionalOrderedList: [],
  },
  // While this slice of state can be used for a component showing all of the user's own reviews.
  // Note the difference between the two data structures and make changes according to your API Docs.



  userReviews: {
 NOT CURRENTLY IMPLEMENTED
}
(Check your API Docs!)
  spotBookings: {
NOT CURRENTLY IMPLEMENTED
  },



  userBookings: {
NOT CURRENTLY IMPLMENTED
    },
    optionalOrderedList: [],
  },
};
```