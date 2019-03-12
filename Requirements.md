## Glossary
* **System:** The platform software about the learning space we are developing
* **Users:** The people who will use the web applications.
	* **Unregistered User**: A person who enters the system with limited access.
	* **Registered User**: A person who has created his/her account and use the application with partial access based on user type.
* **Teacher:** A type of registered user that is allowed to add content to the application
* **Learner:** A type of registered user that is allowed to view the contents in the application and take quizzes.
* **User type:** Type of registered users: Teacher and Learner.
* **Sub-content:** A sub-content is consist of a sub-title and a picture and a short text. A sub-content must have a picture or a short text, sub-title is optional.
* **Lesson:** A lesson consist of a title and a single sub-content or a series of arranged sub-content.
* **Course:** A series of lessons arranged in a sequence by a teacher. A course will have a title, a short text description and a picture all mandatory.
* **Password:** A secret series of characters that enables a user to access his/her own account. The password helps ensure that unauthorized users do not access that account. In addition, data files and programs may require a password.
* **Quiz:** A series of question design to asses learners understanding of the lesson.
* **Question:** A multi-choice question about the content of the lesson. A question will have four choices and a single answer.
* **Pre-requisite:** A condition for being able to take a lesson. It could be a topic, a lesson or a quiz which was answered correctly %100. Not every lesson has a pre-requisite.
* **Tag:** A label attached to a topic for the purpose of identification that has been retrieved from wikidata. A tag is consist of a label(keyword) and a source (wikidata reference (URI)). There will be a relation between a tag and a target (course, lesson, question ...) with an issuer.

## Requirements
### Functional Requirements
1. User Requirements
   * 1.1. Unregistered User Requirements
      * 1.1.1. Users shall be able to view the list of course available.
      * 1.1.2. Users shall be able to view the first lesson of a course.
      * 1.1.3. Users shall be able to sign up to the system by using an email and a 'password'.
          * 1.1.3.1 User shall be able to choose their user type.
          * 1.1.3.2 User shall be able to choose more than one user type.
   * 1.2. Registered User Requirements
      * 1.2.1 Users shall be login to the system using email and 'password'.
         * 1.2.1.1. Users shall be able to reset their password with the 'forgot password' option.
      * 1.2.2. Users shall be able to view the list of course available.
      * 1.2.3.  Teachers shall be able to manage their courses.
         * 1.2.3.1. Teachers shall be able to add a course to the system.
         * 1.2.3.2. Teachers shall be able to add tags to a course that they created.
         * 1.2.3.3. Teachers shall be able to edit a course that they created.
         * 1.2.3.4. Teachers shall be able to make the course invisible by making it inactive.
      * 1.2.4.  Teachers shall be able to manage their course lessons.
         * 1.2.4.1. Teachers shall be able to add a lesson to a course.
         * 1.2.4.2. Teachers shall be able to add tags to a lesson that they created.
         * 1.2.4.3. Teachers shall be able to add pre-requisite to a lesson that they created.
         * 1.2.4.4. Teachers shall be able to edit a lesson that they created.
         * 1.2.4.5. Teachers shall be able to make the lesson invisible by making it inactive.
      * 1.2.5.  Teachers shall be able to manage their lesson quizzes.
         * 1.2.5.1. Teachers shall be able to add a quiz to a lesson.
         * 1.2.5.2. Teachers shall be able to add tags to a quiz that they created.
         * 1.2.5.3. Teachers shall be able to edit a quiz that they created.
         * 1.2.5.4. Teachers shall be able to make the quiz invisible by making it inactive.
      * 1.2.6.  Teachers shall be able to manage their quiz questions.
         * 1.2.6.1. Teachers shall be able to add a question to a quiz.
         * 1.2.6.2. Teachers shall be able to add tags to a question that they created.
         * 1.2.6.3. Teachers shall be able to edit a question that they created.
         * 1.2.6.4. Teachers shall be able to make the question invisible by making it inactive.
      * 1.2.7. Learners shall be able to view a lesson if they fulfilled the pre-requisite.
      * 1.2.8. Learners shall be able to take the quiz of a lesson that they have taken.
         * 1.2.8.1. Learners shall be able to submit the quiz at any stage of the quiz. 
         * 1.2.8.2. Learners shall be able to resume a quiz that they have taken and didn't finish.
         * 1.2.8.3. Learners shall be able to see the answer to the question that they have answered.
      * 1.2.9. Learners shall be able to view the result of a quiz that they have taken.
      * 1.2.10. Learners shall be able to answer the question in a quiz.
      * 1.2.11. Users shall be able to do a search.
         * 1.2.11.1 Users shall be able to search topics by a teacher.
         * 1.2.11.2 Users shall be able to search topics by tags.
         * 1.2.11.3 Users shall be able to search topics by keyword in the topic.
         * 1.2.11.4 Users shall be able to search topics by keyword in the content.
         * 1.2.11.5 Users shall be able to search topics by a question.
         * 1.2.11.1 Users shall be able to search users by name.
      * 1.2.12. Users shall be able to follow other users.
      * 1.2.13. Users shall be able to follow a topic.

2. System Requirements
   * 2.1 System shall assess the quizzes.
   * 2.2 System shall be able to get tags from wikidata base on a keyword entered.

### Non-Functional Requirements