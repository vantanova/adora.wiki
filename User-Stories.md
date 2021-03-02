### **User Story 1: Login**
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

1. Will the user enter a username or an email address to login?
* User will login with an email 

2. Where should the user be redirected after login?
* The user will be redirected to the home page with a new session.

3. What happens if the user doesn't exist yet?
* Redirect to the signup page. 

4. What happens if the user enters the wrong password?
* Display the message "Login failed for the provided username and password"

5. Should this story include allowing a user to reset their password?
* No; could be a future feature.

6. Should logging in use session-based or use token-based authentication?
* Session-based authentication. 

7. How long should the user session last?
*  30 minutes of inactivity or the window is closed.

8. How can I log out?
* Once the user is logged in, there will be a logout button in the navbar that will end the session.

### **User Story 2: Register**
As an unauthorized user, I want to be able to register as a user for Adora via a form, so that I can log in.

1. What information are we collecting from the user?
* We are collecting the username, email, profile photo and password.

2. What does the UX look like? What does the form look like? How simple is it?
* A simple form.

3. Where should the user be redirected after signup?
* User should be redirected to the user home page with a logged-in session.

4. What happens if the user has signed up previously? (what makes a user unique?)
* The user would not be allowed to use an existing email.

5. What are the password requirements?
* Must have one special character, one digit, one capital letter, and one lowercase letter, and be at least 7 characters long.

6. What happens if the user's password isn't strong enough?
* Display a message that indicates the password does not fulfill the strength requirements.

7. Do we need a confirmation email?
* Not for MVP.

8. What data do we need to store?
* Username, email, profile photo, bio and hashed password.

### User Story 3: Posts
As an authorized user I want to be able to create a post that will have a photo, title, likes and upload date.

1. Where on the site can I create a post and where will it be visible?
* The navbar will have a create post button, and it will be visible from the home page. 

2. How many posts can a user have?
* As many as they want to make. 

3. Can posts be deleted?
* They can be deleted.

4. What features can none owners of the post access?
* They can like posts. 

6. What features can the owner access?
* They can delete posts.

### User Story 4: Stickers
1. What are the features of a sticker? 
* Tasks have a title, rarity, and a description. 

2. Can stickers be deleted?
* Tasks can only be viewed in a users profile. 

3. How will the user receive stickers? 
* 3 will be granted to a user upon account creation, the rest will earned.

4. How will a user earn stickers?
* Posts can be given a sticker and it will be removed from the granter.

5. Will stickers always show on a post?
* Given stickers on a post will always appear.

### User Story 5: Profile Page
1. What is on a profile page?
* The profile page will have the user's book of owned sticker, their posts, username, biography section and profile picture.

2. Can a user edit information on their profile page?
* Yes the user information is completely customizable.

3. Can a user view another user's profile page?
* Yes user's can view profile pages that are not their own.

4. Can I delete my profile page?
* No user's can only edit their profile page.

