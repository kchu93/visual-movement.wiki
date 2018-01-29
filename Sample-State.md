```js  
entities: {  
    images: {  
      1: {  
        id: 1,  
        img_url: "https://68.media.tumblr.com/9dd123cde70a7500bb658bce7e239097/tumblr_p1bjik2BIn1sm5cgbo1_1280.jpg",  
        author_id: 1,  
        caption: "NYC"  
        location: "San Francisco"
      },  
      2: {  
        id: 2,  
        img_url: "https://68.media.tumblr.com/baccc6e6446a1d8af1dad4cba32fe33e/tumblr_oxthbqquqZ1sm5cgbo1_1280.jpg",  
        author_id: 1,  
        caption: "Tiles"  
        location: "New York City"
      },  
      3: {
        id: 3,
        img_url: "https://68.media.tumblr.com/6bc935b3394047d0e52c409dddc65f42/tumblr_oxthb7k1JG1sm5cgbo1_1280.jpg",
        author_id: 1,
        caption: 'Car'
        location: "NYC"
      }
    },
    users: {
      1: {
        id: 1,
        username: "kchu",
        img_url: "https://imageproxy.viewbook.com/85180/664b463ea0a8641b3d9b21e870eea8ed_hd.jpg?fit=max&w=640&h=640"
      }
      16: {
        id: 16,
        username: "test_account",
        img_url: "https://imageproxy.viewbook.com/05d917244d3a9dcfd1808b7da7269574_hd.jpg?fit=max&w=640&h=640"
      },
      25: {
        id: 25,
        username: "hello_there",
        img_url: "https://imageproxy.viewbook.com/401381087b5a9951f01974ab7ab45eec_hd.jpg?fit=max&w=640&h=640"
      }
    }
  },
    Followers: {
      1: {
        id: 1,
        follower_username: "test1",
        img_url: "https://imageproxy.viewbook.com/85180/664b463ea0a8641b3d9b21e870eea8ed_hd.jpg?fit=max&w=640&h=640"
      }
      16: {
        id: 16,
        follower_username: "test2",
        img_url: "https://imageproxy.viewbook.com/05d917244d3a9dcfd1808b7da7269574_hd.jpg?fit=max&w=640&h=640"
      },
      25: {
        id: 25,
        follower_username: "test3",
        img_url: "https://imageproxy.viewbook.com/401381087b5a9951f01974ab7ab45eec_hd.jpg?fit=max&w=640&h=640"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username or password"],
    images: ["Image can\'t be uploaded"],
  },
  session: {
    currentUser: {
      id: 1,
      username: "kchu",
    }
  }
}
```