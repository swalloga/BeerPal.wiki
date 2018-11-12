## Frontend Routes
### General
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

### Session Form
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`

### Main Page
* Route: `/#/main` and `/#/main/city/:cityId`

* State: `beers`, `reservations`, `bars`, `cities`, `favorites`

* `BeerIndexContainer` + `BeerIndex`
  * Components:
    * BeerIndexItem
      * State: beers[:id], bars[:id]
* `ReservationsIndexContainer` + `ReservationsIndex`
  * Components:
    * `ReservationsIndexItem`
      * State: `reservations[:id]`

### User Account Page
* Route: `/#/users/:userId`

* State: `users`, `reservations`, `favorites`

* `AccountInfoContainer` + `AccountInfo`

* `ReservationsIndexContainer` + `ReservationsIndex`
  * Components:
    * `ReservationsIndexItem`
      * State: `reservations[:id]`