`store = {`
  `session: {`
    `user: {}`
  `},`
  `spots: {`
    `allSpots: {`
      `[spotId]: {`
        `spotData,`
      `},`
    `},`
    `singleSpot: {`
      `spotData,`
      `SpotImages: [imagesData],`
      `Owner: {`
        `ownerData,`
      `},`
    `},`
  `},`
  `reviews: {`
    `// When on a single spot, use the spot slice.`
    `reviewsBySpot: {`
      `[reviewId]: {`
        `reviewData,`
        `User: {`
          `userData,`
        `},`
        `ReviewImages: [imagesData],`
      `},`

    `},`
    `reviewsByUser: {`
      `[reviewId]: {`
        `reviewData,`
        `User: {`
          `userData,`
        `},`
        `Spot: {`
          `spotData,`
        `},`
        `ReviewImages: [imagesData],`
      `},`
      `optionalOrderedList: [],`
    `},`
  `},`
  