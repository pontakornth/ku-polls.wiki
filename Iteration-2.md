## Goals
1. A poll application has a both publication date and end date. It only collects vote from the publication date until the end date.
2. It is to navigate the poll app.
3. It has better UI and formatting. The result is well formatted into columns. There is no bullet points.

## Features
1. The question model has an attribute `end_date` that signify last day to be able to vote on.
2. There are two additional methods to ease querying.
  - `is_published` returns True when if the current date is later or equal to the starting date.
  - `can_vote` returns True if the current date is later or equal to the starting date and not after the end date.
3. An attempt to vote or view unpublished polls will result in redirection to home page with an error message.
4. The poll result is formatted into columns without bullet points.

## Evaluation Criteria
1. The application passes all unit tests.
2. Users can visit `/` and get redirect to `/polls`.
3. All available questions are listed.
4. An attempt to vote on future or closed questions will fail.
5. The result page is formatted.
6. There is a link to home page in both polls detail and result page.