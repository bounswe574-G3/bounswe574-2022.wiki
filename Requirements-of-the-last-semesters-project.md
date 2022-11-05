These are the requirements of the [last semester's repo.](https://github.com/bounswe574-G3/swe573_2022_repo)

In general, the following requirements are provided. Completion statuses are indicated in parentheses next to the titles.

# Surfing (Completed)
* System shall let users to view/display to the About us, and Spaces.
* Users shall view previously created co-learning spaces with the search button.
* Users shall view the about us page with clicking aboutus button.
* Users shall register or sign-in by using buttons at the main page in the navbar.

# Membership (Completed)
* User shall register with filling the mandatory fields as username, password, confirm password fields.
* User shall edit its profile by changing or adding name, surname or email field.
* User shall change its password by filling old password, new password and confirm password fields.
* System shall record the membership information, sign-in and sign-out times and unsuccessful sign-in attempts (incompleted, logging information will be added).
   * Password shall satisfy the following conditions;
   * password can’t be too similar to other personal information.
   * password must contain at least 8 characters.
   * password can’t be a commonly used password.
   * password can’t be entirely numeric.

# User Account (Completed - except for the details related to the rating issues, these issues were in the first milestone and removed in here.)
* When user signs in, system shall display edit profile and change password buttons to the registered user at side bar. 
* When user creates a space or be a member of a space, system shall let users to reach their member spaces and created spaces by the buttons located at the side bar. 
* When user signs in and click go to space button of any space, system directs him/her to the space content and user shall view the learning steps but not the discussion board if this space were not created by that user or the user is not be a member of that space.
* If a visitor is not registered the platform or a user logout, they shall not view the learning steps or discussion board of the spaces.
* When a space member or the creator send a message within a specific space, system shall only let the space members or creator of the space to view this message simultaneously.

# Rights (Incomplete - these issues were in the first milestone and removed in here.)


# Roles (Partial Completed, lack of invitation issues, these issues were in the first milestone and removed in here.) 
* User that creates the space shall be the creator.
* User that is selected by the creator while creating the space is the member of the space.
   * Space creator shall have the following right for the space that she/he creates.
   * Removing space member out of the space
   * Adding new space member(s) to the space
   * Update the space content and title
   * Delete the space
* Space members shall have the following right in his/her participated space.
   * Asking questions, (incompleted, will be added) 
   * Answering the questions (incompleted, will be added)
   * Sending messages 
   * Glossary (incompleted, will be added)

# Spaces (Completed with some differences, lack of invitation module, space members are predetermined by the creator and creator creates the spaces with predefined users/members )
## Creating the space: 
* Number of space members shall be between 2-9. (incompleted, will not add)
* When users provide following fields, system shall create a co-learning space with a new number adding one to last created space number.
   * Content (Required): No character limitation.
   * Title (Required): This field shall have maximum 50 characters
   * Members: Registered users are displayed in this field.
## Adding Learning Steps
* When a space member or creator provide following fields in a specific space that he/she is a member of or creator, system shall add a learning step with a new number adding one to last created step.
   * Content (Required): This field shall have maximum 50o characters
   * Title (Required): This field shall have maximum 50 characters
   * Attachment (Required): Registered users shall view this field.
## Sending Message
* When a space member or creator provide following fields in a specific space that he/she is a member of or creator, system shall send a message within this specific space.
   * Member Space (Required): Title of the specific space
   * Message (Required): Message content
## Co-learning: 
* Members and the creator of the spaces shall write instant messages in the spaces that are member or creator.
* A members of the spaces shall comment on the other members’ instant messages in a spaces. (incompleted, will be added)
* A members of the spaces shall attach any document, video or audio files to the attachment part of a space. 
* When a creator or a member of a specific space clicks the attachment in the learning steps, system shall display the content of this attachment.

# Blackboard (Incomplete - these issues were in the first milestone and removed in here.)
