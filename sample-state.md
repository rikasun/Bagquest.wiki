
```js
{
entities: {
  users: {
    1: {
      id: 1,
      username: 'Alice',
      }
  users: {
    3: {
      id: 3,
      username: 'Andy',
      }
  },
  pins: {
    1: {
      id: 1,
      description: 'cutest frenchie in the world ',
      authorId: 1,
    },
    2: {
      id: 2,
      title: 'Halloween costume ideas',
      authorId: 3,
    }
  },
  boards: {
    1: {
      id: 1,
      name: 'Pet',
    },
    2: {
      id: 2,
      title: 'Festival',
    }
  },
  userBoard: {
  	1: {
    	id: 1,
      userId: 3,
      boardId: 2
    }
  	2: {
    	id: 2,
      userId: 1,
      boardId: 1
    }
  }
  pinBoard: {
  	1: {
    	id: 1,
      pinId: 1,
      boardId: 1
    }
  	2: {
    	id: 2,
      pinId: 2,
      boardId: 2
    }
  }
  following: {
  	1: {
    	id: 1,
      followerId: 1,
      boardId: 2
    }
  	2: {
    	id: 2,
      followerId: 3,
      boardId: 1
    }
  }
}
ui: {
    loading: true/false
  },
errors: {
    login: ["Incorrect username/password combination"],
  },
session: { currentUserId: 3 }
}
```
