# User Stories

##  Sign-up
   * As unauthorized and unregistered user, I want to be able to see the signup button on the landing page
   * I want to input my username, email, first name, last name, and address into the signup form
   * On successful profile creation, I should be directed to the landing page where I can use the site to its 
     full extent.
   * Any sign-up errors are displayed before sign-up submission
##  Log-in  
   * As a user that is not logged in, I want to be able to see the login button on the landing page
   * Logging in will give me full access to the site.
##  Demo-User
   * A demo user button will be available near the sign-up and log-in buttons
   * A demo user can use the site to it's full extent without a proper profile
##  Log Out
   * Any user can log out of their profile or demo profile with a simple log out button in the header

***


##   Services
   * Any user can see all of the services and service detail pages including service reviews.
   * The all services page will display the image and information in containers. These containers will be 3 columns across on the webpage.
   * The service detail page will display the image uploaded by the service provider. It will also display the service details and reviews from other users.
   * Only the logged-in user will be able to create their service, update their service, delete their service, book a service, review a service and track bookings.
   * Creating and updating a service will take the user to a form page that will take in their job title, provider name, description and price of the service.
   * Once a service is created, the user will be directed to the my services page where they can view the services that they have posted. 
##   Bookings
   * Only a logged-in user may book a service
   * Bookings form will take in a start time and date
   * The clicking the booking button on service detail will open a modal to schedule the booking, then finalize billing.
   * On submission, the booking form will redirect to the 'My Tasks' page.
##   My Booked Tasks page
   * This page will display the current service bookings and the previously booked services. 
   * A user can update their booking times and delete their booking from this page.
   * Deleting a booking will prompt a delete-confirmation-modal
   * Updating a booking will prompt the same booking modal as on creation, but with the current data already populated. 
##  Reviews
   * A logged-in user may post a review on a service. An unlogged-in user MAY NOT POST A REVIEW.
   * Any user will see the review on the service detail page
   * A user can delete their review and their review only.
   * A user cannot post more than one review on a particular service
   * A user cannot post a review for a service that they already own.
