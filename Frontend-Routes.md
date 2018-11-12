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
![session_form](https://github.com/swalloga/BeerPal/blob/master/app/assets/images/beerpal_sessionform.png?raw=true)

### Main Page
* Route: `/#/main` and `/#/main/city/:cityId`

* State: `beers`, `reservations`, `bars`, `cities`, `favorites`

* `BeerIndexContainer` + `BeerIndex`
  * Components:
    * `BeerIndexItem`
      * State: `beers[:id]`, `bars[:id]`
* `ReservationsIndexContainer` + `ReservationsIndex`
  * Components:
    * `ReservationsIndexItem`
      * State: `reservations[:id]`

![](https://github.com/swalloga/BeerPal/blob/master/app/assets/images/beerpal_main_page.png?raw=true)
  
### User Account Page
* Route: `/#/users/:userId`

* State: `users`, `reservations`, `favorites`

* `AccountInfoContainer` + `AccountInfo`

* `ReservationsIndexContainer` + `ReservationsIndex`
  * Components:
    * `ReservationsIndexItem`
      * State: `reservations[:id]`

![User Account page](https://github.com/swalloga/BeerPal/blob/master/app/assets/images/user_account_page.png?raw=true)