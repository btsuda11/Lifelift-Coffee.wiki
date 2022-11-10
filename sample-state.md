```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Coffee",
        lastName: "Lover",
        email: "coffeelover@gmail.com"
      }
    },
    cartItems: {
      1: {
        id: 1,
        name: "Medium Roast",
        productType: "Ground",
        price: 27.95,
        quantity: 3,
        shopperId: 1,
        productId: 1,
        photoUrls: "..."
      }
    },
    products: {
      mediumRoast: [
        {
          id: 1,
          name: "Medium Roast",
          amount: 1,
          category: "Light Medium Dark Roasts",
          productType: "Ground",
          description: "...",
          price: 27.95,
          photoUrls: "..."
        }
      ]
    },
    reviews: {
      1: {
        id: 1,
        reviewerName: "Coffee Lover",
        title: "Awesome coffee", 
        body: "Smooth great quality coffee! Love",
        rating: 5,
        productId: 1,
        reviewerId: 1    
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid email or password"],
    signup: ["Invalid email or password"],
    reviewForm: ["Missing field(s) in review"]
  },
  session: { currentUserId: 1 }
}
```