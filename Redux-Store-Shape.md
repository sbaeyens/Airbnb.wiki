`store = {`
  `session: {`
    `user: {`
      `id,`
      `username,`
      `email,`
      `firstName,`
      `lastName`
    `}`
  `},`
  `spots: {`
    `spotId: {`
      `id,`
      `ownerId,`
      `address,`
      `city,`
      `state,`
      `country,`
      `lat,`
      `lng,`
      `name,`
      `description,`
      `price,`
      `createdAt,`
      `updatedAt,`
      `avgRating,`
      `previewImage`
    `}`
   `},`
   `spot: {`
    `id,`
    `ownerId,`
    `address,`
    `city,`
    `state,`
    `country,`
    `lat,`
    `lng,`
    `name,`
    `description,`
    `price,`
    `createdAt,`
    `updatedAt,`
    `avgStarRating,`
    `numReviews,`
    `SpotImages: [`
      `{`
        `id,`
        `url,`
        `preview`
      `}`
    `],`
    `Owner: {`
      `id,`
      `firstName,`
      `lastName`
    `}`
  `},`
  `reviews: {`
    `reviewId: {`
      `id,`
      `userId,`
      `spotId,`
      `review,`
      `stars,`
      `createdAt,`
      `updatedAt,`
      `User: {`
        `id,`
        `firstName,`
        `lastName`
      `},`
      `ReviewImages: [`
        `{`
          `id,`
          `url`
        `}`
      `]`
    `}`
  `}`
`}`