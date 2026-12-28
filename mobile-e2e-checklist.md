# Urban Lunch — Mobile App E2E & UX QA Checklist

* **QA Engineer:** Gregory Kaloyerakis
* **Metrics:** 44 Total Test Cases | 39 Passed (88.6%) | 5 Failed (11.4%) | 5 Jira Tickets (`KAN-6`, `KAN-9`, `KAN-11`, `KAN-12`, `KAN-13`)

## Full Test Case Checklist (44 Cases)

| ID | Test Case Description | Status | Jira |
| :---: | :--- | :---: | :---: |
| 1 | The map shows the pickup points. | Passed | N/A |
| 2 | The pickup points are identifiable on the map. | Failed | [KAN-9](https://gregoryjkaloyerakis.atlassian.net/browse/KAN-9) |
| 3 | The user can select a pickup point. | Passed | N/A |
| 4 | The user can confirm an order. | Passed | N/A |
| 5 | Tapping the same pickup point again removes the highlight. | Passed | N/A |
| 6 | Selecting a different pickup point switches the highlight correctly. | Passed | N/A |
| 7 | The selected pickup point name appears in the footer. | Passed | N/A |
| 8 | The restaurant dropdown list contains all restaurants. | Passed | N/A |
| 9 | Selecting a restaurant highlights the correct point on the map. | Passed | N/A |
| 10 | The selected restaurant is treated as the selected pickup point. | Passed | N/A |
| 11 | The footer shows Step 1 as active. | Passed | N/A |
| 12 | The Next button is inactive when no pickup point is selected. | Passed | N/A |
| 13 | The Next button becomes active after selecting a pickup point. | Passed | N/A |
| 14 | Tapping Next moves the user to the dish selection screen. | Passed | N/A |
| 15 | The dish list displays dish name, `+` button, and arrow. | Passed | N/A |
| 16 | Tapping anywhere except `+` opens the dish details screen. | Passed | N/A |
| 17 | Tapping `+` adds the dish to the order list. | Passed | N/A |
| 18 | The dish is added from the nearest restaurant. | Passed | N/A |
| 19 | The footer shows Step 1 complete and Step 2 active. | Passed | N/A |
| 20 | The Next button is inactive when no dishes are selected. | Passed | N/A |
| 21 | The Next button becomes active after at least one dish is added. | Passed | N/A |
| 22 | Tapping Next moves the user to the order confirmation screen. | Passed | N/A |
| 23 | Dish details show photo. | Passed | N/A |
| 24 | Dish details show description. | Passed | N/A |
| 25 | Dish details show ingredients. | Passed | N/A |
| 26 | Dish details show restaurant name. | Failed | [KAN-11](https://gregoryjkaloyerakis.atlassian.net/browse/KAN-11) |
| 27 | The back arrow returns to the dish list. | Passed | N/A |
| 28 | Tapping the restaurant name adds the dish to the order list. | Passed | N/A |
| 29 | Long restaurant names display correctly without UI overflow. | Passed | N/A |
| 30 | The selected pickup point name is displayed on the confirmation screen. | Passed | N/A |
| 31 | The dish list shows dish names and quantities only. | Passed | N/A |
| 32 | The total amount includes all dish prices. | Passed | N/A |
| 33 | The total amount includes the delivery price. | Failed | [KAN-6](https://gregoryjkaloyerakis.atlassian.net/browse/KAN-6) |
| 34 | The list scrolls if long. | Passed | N/A |
| 35 | Tapping Order moves the user to the order tracking screen. | Passed | N/A |
| 36 | The order tracking screen shows remaining cooking time. | Failed | [KAN-12](https://gregoryjkaloyerakis.atlassian.net/browse/KAN-12) |
| 37 | The order tracking screen shows remaining delivery time. | Passed | N/A |
| 38 | The order tracking screen shows the delivery cost. | Passed | N/A |
| 39 | The delivered screen appears automatically when the timer expires. | Passed | N/A |
| 40 | The delivered screen shows the pickup point address. | Failed | [KAN-13](https://gregoryjkaloyerakis.atlassian.net/browse/KAN-13) |
| 41 | The delivered screen warns the user to pick up the order before it gets cold. | Passed | N/A |
| 42 | Tapping `'I got the order'` returns the user to the start screen. | Passed | N/A |
| 43 | Denying geolocation permission shows an error message. | Passed | N/A |
| 44 | Trying to order with zero dishes shows an error message. | Passed | N/A |
