Redux stores:
store = {
  // To keep things simple and not have nested objects/arrays we are going to
  // separate the route logic. (Refer to API Docs for more information)
  session: {},
  allSpots: {
    [spotId]: {
      spotData,
    },
    optionalOrderedList: [],
  },