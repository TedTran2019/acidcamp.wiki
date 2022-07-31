This project is simply a BaseCamp clone, a project management and team communication application. 

1. Roll authentication and permissions using Devise, Omniauth, and Pundit

> * Users can sign up, sign in, sign out
> * Demo login to test the site
> * Can't use certain features without being logged in or being an admin

2. Pages for the projects resource

> * Button to filter by created by me/shared with me
> * Use Kaminari to handle pagination on projects page

3. Project page

> * Admins can create discussions, anybody associated with the project can send messages in said discussions. Essentially a chatroom, so let's use websockets!
> * Can attach images. (AWS S3 + ActiveStorage)

4. Utilize Hotwire (Turbo and Stimulus) to make the frontend more dynamic and prevent full page renders when only a frame has been changed. 