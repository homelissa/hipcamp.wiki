
## Functional Component Hierarchy:
* `Root`
  * `App`
    * `Global navigation`
    * `Main Page`
    * `Footer`

## `Global Navigation`:
* Components:
  * `SessionButtons`
     * State: `session`

## `Listing Index Container`:
* Components:
  * `Listing Index Item`
     * State: `listings[:id]`

[![Landing_Page.png](https://s33.postimg.cc/i3ly7ulgf/Landing_Page.png)](https://postimg.cc/image/jiniwkmjf/)

## `Session Form Container`:
* Components:
  * `SessionForm`
  * `SessionLinks`
     * State: `session`

[![Log_In.png](https://s33.postimg.cc/itdxbs0sf/Log_In.png)](https://postimg.cc/image/m08gvel8b/)

## Search Result / Filtered Listings:
* Components:
  * `Search Filter Container`
    * `Search Filter`
      * `Search Filter Item`
  * `Listing Index Container`
    * `Listing Index`
       * `Listing Index Item`
          * State: `listings[:id]`
  * Google Maps API

[![Search_Result.png](https://s33.postimg.cc/9b4zk4xqn/Search_Result.png)](https://postimg.cc/image/3zq2zfbnv/)

## Listings:
* Components:
  * `Listing Container`
    * `Listing Item Show`
       * State: `listings[:id]`
  * `Reviews Container`
    * `Reviews Show`
       * State: `reviews[:id]`

[![Listings.png](https://s33.postimg.cc/ytxbx7eqn/Listings.png)](https://postimg.cc/image/4p8vbu9nf/)

## Bookings:
* Components:
  * `Booking Container`
     * State: `bookings[:id]`
  * functional calendar picker API component

[![Bookings.png](https://s33.postimg.cc/adf62x173/Bookings.png)](https://postimg.cc/image/t5r16hxl7/)
[![Booking_Successful.png](https://s33.postimg.cc/ibe6hy8wf/Booking_Successful.png)](https://postimg.cc/image/578m59guj/)

## Reviews:
* Components:
  * `Reviews Index Container`
     * `Reviews Index`
        * `Reviews Index Item`
        * State: `reviews[:id]`

[![Reviews.png](https://s33.postimg.cc/pnp6rw19r/Reviews.png)](https://postimg.cc/image/huyizwvaj/)