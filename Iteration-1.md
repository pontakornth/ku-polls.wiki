## Goals
A working poll application. It allows visitors to view and answer questions.
The application counts "votes" for each response and display the summary of selected question to visitors.

## Features
1. There is a page that display available poll questions.
2. Each poll question contains publication date. It will not display on the page until the publication date.
3. Each poll question has a link to question page that display the question and choices. User can choose their choice and click "Submit"
button to vote. Their choice will be recorded.
4. After voting, user can see the summary of that poll question. Summary includes choices and number of votes.
5. Both questions and choices are saved in the database.
6. Admin interface is used to create both questions and choices. There is no custom interface yet.

## Evaluation Criteria
1. The application can run without problem.
2.  User can choose a question, see all choices, and vote on a choice. Their choice is saved to the database.
3. After voting, user can view total votes on that question.
4. The application passes all unit tests.
5. All navigations links are valid. It should not link to 404 page.
6. There are some CSS styling and texts are easy to read.
7. There are at least 2 interesting questions. No dull questions such as "How are you today?"
8. All code are commited on `iteration1` branch and merged to `master` branch.