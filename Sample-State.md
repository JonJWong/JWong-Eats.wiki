```javaScript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'coolguy123',
        email: 'imthecoolest@gmail.com'
      },
      2: {
        id: 2,
        username: 'notsocoolguy123'
        email: 'notthatcool@gmail.com'
      },
      3: {
        id: 3,
        username: 'thecoolestguy123'
        email: 'toocool123@gmail.com'
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: 'Pizza Hut',
        address: 'will get from google maps',
        rating: 4.5,
        menuId: 1
      },
      2: {
        id: 2,
        name: 'Taco Bell'
        address: 'will get from google maps',
        rating: 4.7,
        menuId: 2
      },
      3: {
        id: 3,
        name: 'Combination Pizza Hut and Taco Bell'
        address: 'will get from google maps',
        rating: 4.3,
        menuId: 3
      }
    },
    menus: {
      1: {
        id: 1,
        restaurantId: 1,
        menuId: 1,
      },
      2: {
        id: 2,
        restaurantId: 2,
        menuId: 2,
      },
      3: {
        id: 3,
        restaurantId: 3,
        menuId: 3,
      }
    },
    menu-items: {
      1: {
        id: 1,
        itemName: 'Pepperoni Pizza',
        itemPrice: '14.99',
        menuId: 1,
      },
      2: {
        id: 2,
        itemName: 'Steak Taco',
        itemPrice: '2.99',
        menuId: 2,
      },
      3: {
        id: 3,
        itemName: 'Fountain Soda',
        itemPrice: '1.99',
        menuId: 3,
      }
    }
    session: {
      currentUser: {
        id: 1,
        username: 'coolguy123'
      }
      errors: {
        login: ['Incorrect Username or Password'],
        cart: ['Cart cannot be empty']
      }
    }
  }
}
```