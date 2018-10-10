  # Sample State

  ```js
  {
    entities: {
      users: {
        1: {
          id: 1,
          username: 'Alice',
        },
      users: {
        3: {
          id: 3,
          username: 'Bob',
        }
      },
      pins: {
        1: {
          id: 1,
          description: 'Nina',
          authorId: 1,
        },
        2: {
          id: 2,
          description: 'Peekaboo',
          authorId: 3,
        }
      },
      boards: {
        1: {
          id: 1,
          title: 'Gabriela Hearst',
        },
        2: {
          id: 2,
          title: 'Fendi',
        }
      },
      userBoard: {
      	1: {
        	id: 1,
          userId: 3,
          boardId: 2
        },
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
        },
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
        },
      	2: {
        	id: 2,
          followerId: 3,
          boardId: 1
        }
      }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 3 }
  }
  ```