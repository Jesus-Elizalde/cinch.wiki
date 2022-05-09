## `Splash`
This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.
* get /

## `Auth/Users`
Users can sign up, log in, or log in as demo user.
* GET /signup
* POST /signup
* GET /login
* POST /login

## `Business`
* GET /business : get business details
* POST /business : make a business
* Put /business : edit business details

## `Customers`
* GET /customers : get a list of all customers 
* GET /customers/:customerId : get details about a specific customer
* POST /customers: add a new customer
* PUT /customers/:projectId: edit details of a customer
* DELETE /customers/:projectId: delete a customers, including all associated records

## `Jobs`
* GET /jobs : get a list of all jobs 
* GET /jobs/:jobsId : get details about a specific job
* POST /jobs: add a new job
* PUT /jobs/:jobsId: edit details of a job
* DELETE /jobs/:jobsId: delete a job, including all associated records


