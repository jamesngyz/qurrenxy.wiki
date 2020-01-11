Microservice architecture and implementation, demonstrated in the form of a simplified currency trading platform.

## Technologies / concepts to demonstrate

* Microservice architecture
* Event driven architecture
* Spring Boot, Spring Security, Spring Data

### Details to implement

* JWT
* MQ
* Bean validation annotations
* org.springframework.data.jpa.domain.Specification
* Race condition handling
  * Optimistic locking
  * Pessimistic locking

## Sequence diagram

![sequence diagram](assets/sequence_diagram_x2.png)

## Services

<table>
  <tr valign="top">
    <th>Service</th>
    <th>Data</th>
    <th>Functions</th>
    <th>Endpoints</th>
  </tr>
  <tr valign="top">
    <td><b>user-service</b></td>
    <td>
      <ul>
        <li>username</li>
        <li>password hash</li>
        <li>email</li>
        <li>bio</li>
        <li>role</li>
        <li>status</li>
        <br>
        <li>currency code</li>
        <li>balance</li>
        <br>
        <li>transactions</li>
        <li>currency codes</li>
        <li>currency pairs</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Create account</li>
        <li>Sign in</li>
        <li>Update bio</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>POST /signup</li>
        <li>POST /signin</li>
        <li>POST /signout</li>
        <li>PATCH /users/{id}</li>
        <li>GET /users/{id}</li>
        <li>GET /users</li>
      </ul>
    </td>
  </tr>
  <tr valign="top">
    <td><b>exchange-service</b></td>
    <td>
      <ul>
        <li>user id</li>
        <li>pair code</li>
        <li>quotation</li>
        <li>action</li>
        <li>units</li>
        <br>
        <li>pair code</li>
        <li>purchaser id</li>
        <li>seller id</li>
        <li>purchase units</li>
        <li>sale units</li>
        <li>quotation</li>
        <br>
        <li>pair code</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Create order</li>
        <li>Match orders</li>
        <li>Execute orders</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>POST /orders</li>
        <li>PUT /orders/{id}</li>
        <li>GET /orders</li>
        <li>GET /trades</li>
      </ul>
    </td>
  </tr>
  <tr valign="top">
    <td><b>currency-service</b></td>
    <td>
      <ul>
        <li>code</li>
        <li>name</li>
        <li>initial units</li>
        <li>status</li>
        <br>
        <li>pair code</li>
        <li>base currency</li>
        <li>quote currency</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Create currency</li>
        <li>Update currency</li>
        <li>Create currency-pair</li>
        <li>Update currency-pair</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>POST /currencies</li>
        <li>PATCH /currencies/{id}</li>
        <li>GET /currencies</li>
        <li>POST /pairs</li>
        <li>PATCH /pairs/{id}</li>
        <li>GET /pairs</li>
      </ul>
    </td>
  </tr>
</table>

## Entities

### User Service

![ERD - User Service](assets/entity_relationship_diagram-user_service.png)

### Exchange Service

![ERD - Exchange Service](assets/entity_relationship_diagram-exchange_service.png)

### Currency Service

![ERD - Currency Service](assets/entity_relationship_diagram-currency_service.png)

## Screens

<table>
  <tr valign="top">
    <th>Screen</th>
    <th>Display</th>
    <th>Actions</th>
  </tr>
  <tr valign="top">
    <td>Home</td>
    <td>
      <ul>
        <li>Create-account tab</li>
          <ul>
            <li>Username field</li>
            <li>Password field</li>
            <li>Confirm password field</li>
          </ul>
        <li>Sign-in tab</li>
          <ul>
            <li>Username field</li>
            <li>Password field</li>
          </ul>
      </ul>
    <td>
      <ul>
        <li>Create account</li>
        <li>Sign in</li>
      </ul>
    </td>
  </tr>
  <tr valign="top">
    <td>Profile</td>
    <td>
      <ul>
        <li>Username</li>
        <li>Currency balances</li>
        <li>Email field</li>
        <li>Bio field</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Update email</li>
        <li>Update bio</li>
      </ul>
    </td>
  </tr>
  <tr valign="top">
    <td>History</td>
    <td>
      <ul>
        <li>User's past transactions</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Filter/sort by currency, date</li>
      </ul>
    </td>
  </tr>
  <tr valign="top">
    <td>Trade</td>
    <td>
      <ul>
        <li>Currency-pair dropdown</li>
        <li>Chart</li>
        <li>Current quotation</li>
        <li>Amount field</li>
        <li>Buy / Sell buttons</li>
        <li>Trade button</li>
      </ul>
    </td>
    <td>
      <ul>
        <li>Input amount</li>
        <li>Select buy / sell</li>
        <li>Trade</li>
        <li>Confirm trade</li>
      </ul>
    </td>
  </tr>
  <tr valign="top">
    <td>Leaderboard</td>
    <td>
      <ul>
        <li>Top 5 traders per currency</li>
          <ul>
            <li>Username</li>
            <li>Amount of currency</li>
          </ul>
      </ul>
    </td>
    <td>
      <ul>
        <li>Click on username to view profile</li>
        <ul>
          <li>Username</li>
          <li>Currency balances</li>
        </ul>
      </ul>
    </td>
  </tr>
</table>