```js
entities: {
    images: {
      1: {
        id: 1,
        imgUrl: "https://68.media.tumblr.com/9dd123cde70a7500bb658bce7e239097/tumblr_p1bjik2BIn1sm5cgbo1_1280.jpg",  
        authorId: 1,
        description: "NYC"
        location: "San Francisco"
      },
      2: {
        id: 2,
        imgUrl: "https://68.media.tumblr.com/baccc6e6446a1d8af1dad4cba32fe33e/tumblr_oxthbqquqZ1sm5cgbo1_1280.jpg",  
        authorId: 1,
        description: "Tiles"
        location: "New York City"
      },
      3: {
        id: 3,
        imgUrl: "https://68.media.tumblr.com/6bc935b3394047d0e52c409dddc65f42/tumblr_oxthb7k1JG1sm5cgbo1_1280.jpg",
        authorId: 1,
        description: "Car"
        location: "NYC"
      }
    },
    users: {
      1: {
        id: 1,
        username: "kchu",
        profileImage: "https://imageproxy.viewbook.com/85180/664b463ea0a8641b3d9b21e870eea8ed_hd.jpg?fit=max&w=640&h=640"
        description:"photographer from nyc"
      }
      16: {
        id: 16,
        username: "test_account",
        profileImage: "https://imageproxy.viewbook.com/05d917244d3a9dcfd1808b7da7269574_hd.jpg?fit=max&w=640&h=640"
        description:"photographer from sf"
      },
      25: {
        id: 25,
        username: "hello_there",
        profileImage: "https://imageproxy.viewbook.com/401381087b5a9951f01974ab7ab45eec_hd.jpg?fit=max&w=640&h=640"
        description:"photographer from seattle"
      }
    }
    Followers: {
      1: {
        id: 1,
        followerUsername: "test1",
        imgUrl: "https://imageproxy.viewbook.com/85180/664b463ea0a8641b3d9b21e870eea8ed_hd.jpg?fit=max&w=640&h=640"
      }
      16: {
        id: 16,
        followerUsername: "test2",
        imgUrl: "https://imageproxy.viewbook.com/05d917244d3a9dcfd1808b7da7269574_hd.jpg?fit=max&w=640&h=640"
      },
      25: {
        id: 25,
        followerUsername: "test3",
        imgUrl: "https://imageproxy.viewbook.com/401381087b5a9951f01974ab7ab45eec_hd.jpg?fit=max&w=640&h=640"
      }
    }
Likes: {
      1: {
        id: 1,
        userLiked: "test1",
        img_url: "https://imageproxy.viewbook.com/85180/664b463ea0a8641b3d9b21e870eea8ed_hd.jpg?fit=max&w=640&h=640"
      }
      16: {
        id: 16,
        userLiked: "test2",
        img_url: "https://imageproxy.viewbook.com/05d917244d3a9dcfd1808b7da7269574_hd.jpg?fit=max&w=640&h=640"
      },
      25: {
        id: 25,
        userLiked: "test3",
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
