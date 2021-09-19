```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Jonah",
        lastName: "Hill",
        email: "greenbeans420@bmail.com",
        reviewIds: [2] 
      },
      2: {
        id: 2,
        firstName: "Adam",
        lastName: "Lavine",
        email: "coolbeans123@zmail.com",
        reviewIds: [3]
      },
      3: {
        id: 3,
        fname: "George",
        lname: "Lopez",
        email: "theshow@smail.com",
        reviewIds: [1]
      },
    },
    businesses: {
      1: {
        id: 1,
        name: "The Green Bean",
        address: "123 California St",
        city: "San Francisco",
        state: "CA",
        zipcode: "94115",
        url: "ilovebeans.com",
        phone: "4159547777",
        owner_id: 1,
        price_range: "3",
        opening_hours: "9:00AM-10:00PM",
        lat: "37.79",
        long: "-122.40",
        reviewIds: [1]
      },
      2: {
        id: 2,
        name: "The Sugar Academy",
        address: "123 Post St",
        city: "San Francisco",
        state: "CA",
        zipcode: "94108",
        url: "bigtimesugarrush.com",
        phone: "6207770000",
        owner_id: 2,
        price_range: "2",
        opening_hours: "6:00AM-9PM",
        lat: "37.79",
        long: "-122.40",
        reviewIds: [2, 3]
      }
    },
    reviews: {
      1 : {
        id: 1,
        body: "The green decor is very nice",
        authorId: 2,
        businessId: 1,
        rating: 5
      },
      2 : {
        id: 2,
        body: "The food is too sweet",
        authorId: 1,
        businessId: 2,
        rating: 2
      },
      3 : {
        id: 3,
        body: "Very unique tasting food",
        authorId: 3,
        businessId: 2,
        rating: 5
      }
    },
    cuisines: {
      1 : {
        id: 1,
        cuisineType: "Chinese" 
      },
      2 : {
        id: 2,
        cuisineType: "Vegetarian"
      },
      3 : {
        id: 3,
        cuisineType: "Mexican"
      }
    },
    businessCuisines: {
      1 : {
        id: 1,
        cuisineId: 2,
        businessId: 1
      },
      2 : {
        id: 2,
        cuisineId: 1,
        businessId: 3
      },
      3 : {
        id: 3,
        cuisineId: 3,
        businessId: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body/ rating cannot be blank"]
  },
  session: { currentUserId: 1}
}
```







