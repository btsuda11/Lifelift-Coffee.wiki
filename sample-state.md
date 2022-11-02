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
        quantity: 3,
        shopperId: 1,
        productId: 1
      }
    },
    products: {
      mediumRoast: {
        name: "Medium Roast",
        imageUrl: "/images/products/1.svg"
      }
    },
    reviews: {
      1: {
        id: 1,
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