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
        menu_id: 1
      },
      2: {
        id: 2,
        name: 'Taco Bell'
        address: 'will get from google maps',
        rating: 4.7,
        menu_id: 2
      },
      3: {
        id: 3,
        name: 'Combination Pizza Hut and Taco Bell'
        address: 'will get from google maps',
        rating: 4.3,
        menu_id: 3
      }
    },
    menus: {
      1: {
        id: 1,
        restaurant_id: 1,
        menu_id: 1,
      },
      2: {
        id: 2,
        restaurant_id: 2,
        menu_id: 2,
      },
      3: {
        id: 3,
        restaurant_id: 3,
        menu_id: 3,
      }
    },
    menu-items: {
      1: {
        id: 1,
        item_name: 'Pepperoni Pizza',
        item_price: '14.99',
        menu_id: 1,
      },
      2: {
        id: 2,
        item_name: 'Steak Taco',
        item_price: '2.99',
        menu_id: 2,
      },
      3: {
        id: 3,
        item_name: 'Fountain Soda',
        item_price: '1.99',
        menu_id: 3,
      }
    }
    session: {
      current_user: {
        id: 1,
        username: coolguy123
      }
      errors: {
        login: ['Incorrect Username or Password'],
        cart: ['Cart cannot be empty']
      }
    }
  }
}
```