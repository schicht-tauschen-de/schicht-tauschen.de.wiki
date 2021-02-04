# General concept

Upon registration, a user should provide the following information:

- email
- username
- login
- full name

after registration, he can add multiple companies to his profile. this enables him to share shifts for multiple workplaces under one account.

**for each account, he should be able to provide a different email address. Maybe he uses different addresses for each workplace.**

# Registration flow from API perspective

1. POST call to registration endpoint
   1. request body
      1. username
      2. password
      2. full name
      3. email address
   2. response body
      1. status (true/false)
1. GET call to activation endpoint
   1. path parameters
      1. user ID
      2. pending action key
   2. response body
      1. status (true/false)
2. GET call to available-departments endpoint
   1. response body
      1. available companies with their departments
3. (Multiple) POST calls to join-department endpoint
   1. request body
      1. department ID