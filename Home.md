Welcome to the AssessmentSystem wiki!

Assessment System is assessment creating and assessment taking tool. 
1. 1. user can login with username and password.
1. 2. admin users can create questions.
1.  1. Question types: Multiple choice, true false, multiple select(choose many)
1. 3. admin users can add questions into assessment.
1. 4. students(users) can take the test.
1. 5. tests submitted by students are graded and the grades are displayed to the student.
1.  1. grades are ratio numbers. displayed as (points scored/total points)
 
1. User Management
   There are 2 types of users. 
     1. Student
        Tasks handled by Student
            1. login using username and password
            2. take test
     2. Admin
        Tasks handled by Admin
            1. create assessment
            2. create question into the assessment


Modules
Login
Take assessment
    1. Student clicks start assessment button to start the test.
    2. Student is displayed one question at a time. Students answers the question and clicks next button
    3. The answer is recorded and next question is displayed after the next button is clicked
    4. At the end of questions, users can submit the assessment.
    5. When the assessment is submitted the final score is displayed to the student.

Create assessment
    1. Admin goes to assessment list page, and clicks a button to add assessment.
    2. The assessment create form is displayed. Admin fills assessment name and saves the assessment. (Once the assessment is created the request is redirected to add/edit question page).
    3. Admin can see a page that lists all the assessment created. Each assignment in the list have 2 action buttons: edit and questions.
        1. edit button takes to the form to update name of the assessment.
        2. questions button displays list of questions.

Create Questions
    1. Admin goes to question list page, and clicks a button to add question.
    2. The assessment create form is displayed. Admin selects the type of question question to be added.
    3. Based on the question type selected additional fields are displayed specific to the type of question.
    4. Once the question is created the request is redirected to question list page. Each question in the list have an action button: edit.
    5. edit button takes to the add/edit question page which displays the same form as add question page with the form fields filled.

