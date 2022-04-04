Implementation due 2 April 2022

## Specification
* House owners can edit details associated with their house.
* The following information can be edited by the owner:
  * Total rent
  * Maximum occupancy
  * Address
  * Owner contact number
  * Occupant details (detailed below)
* Occupants can edit details associated with themself but not the house.
* The following information can edited by the occupant:
    * Percentage of rent to pay
    * Contact number
    * Date joined
    * Contract ending date
* Occupants can be removed from a house either by themself or by the owner.
* Details of a specific flat are only available if a user is an occupant of that flat.

## Back-End Specification
* Adds the following schema fields:
  * House
    * rent
    * maxOccupants
  * User
    * rentPercentage
    * contact
    * dateJoined
    * contractEndingDate

* Add the following endpoints:
  * PUT /house/update
    * Update the current house details
  * PUT /user
    * Update details for a specific user
* Update the following endpoints:
  * GET /user
    * Includes the newly added user fields
  * POST /user
    * Includes the newly added user fields

## Front-End Specification
  * Add a new PRIVATE page in AUTHENTICATED ROUTES - /manage-flat
  * The top of the page should have a section titled with the name of the house.
    * This section should have a card where the following house values can be edited:
      * Total rent
      * Maximum occupancy
      * Address
      * Owner contact number
    * This card should have a 'Save' button for changes to be published.
  * The second part of the page should display the title 'Occupants'
    * Below this title should be a vertically stacked list of Occupant Cards
      * Each card displays the following information:
        * Percentage of rent to pay
        * Contact number
      * If the card is clicked it should expand and allow editing of these details:
        * Percentage of rent to pay
        * Contact number        
        * Date joined
        * Contract ending date
      * The card should have 'Save' button for changes to be published.

![screencapture-localhost-3001-manage-flat-2022-04-05-11_02_30](https://user-images.githubusercontent.com/37087904/161646365-cc8247cb-cfc0-451a-880e-dcdd4c6340fd.png)

 