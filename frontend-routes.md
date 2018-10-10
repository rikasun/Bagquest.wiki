## Frontend Routes

Our components are organized as follows:

+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`


The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `PinIndex`
    + `PinIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `BoardIndex`
    + `BoardIndexItem`
+ `/pins/new`
  + `PinForm`
+ `/pins/:pinId`
  + `PinShow`
+ `/pins/:pinId/edit`
  + `PinForm`
+ `/boards/new`
  + `BoardForm`
+ `/boards/:boardId`
  + `BoardShow`
+ `/boards/:boardId/edit`
  + `BoardForm`
