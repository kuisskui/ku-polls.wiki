## Goal

The objective of this iteration is to improve the navigation and page layout, add an end date for a poll, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.

Another objective is to externalize configuration data for security and portability.

## Features

1. Display a page showing improved navigation and page layout.
2. Each poll question has a end date for voting.
3. If someone navigates to a poll detail page when voting is not allowed, redirect them to the polls index page and show an error message on the page.
4. If someone goes to the base URL of the web site, such as http://localhost:port/, redirect them to the polls index page.
5. Allow visitor to view results without voting.
6. Improve the appearance of voting results page.

## Tasks

All tasks should be recorded on [Project Board for Iteration 1](https://github.com/users/kuisskui/projects/3/views/1?filterQuery=iteration%3A1).

1. Create a task board on Github for this iteration, and enter tasks.
2. Create an “Iteration 2” task board and define tasks.
3. Create an iteration2 branch for your work.
4. 

## Milestones

1. Application displays a page showing improved navigation and page layout.
2. The questions can be voted before end date.
3. The application handles redirects for redirecting users to the appropriate page.

## Evaluation Criteria

1. Application runs, displays list of current poll questions.
2. User can select a poll question, see a list of choices, select a choice, and submit his choice.  His selection is added to the "vote" count for the selected choice.
3. After user submits his choice, application shows vote totals for each answer to a question.
4. User can not vote when end date is over.
5. Redirect the user to the right page.
6. Application passes all unit tests.
7. All navigation links work correctly.
8. Application has some CSS styling and text is easy to read.
9. All code committed to Github on `iteration2` branch and merged into `master`.

## Retrospective Summary

> Review your work and what you learned about applying a process and/or technology.
>
> Summarize what you learned here. This is a reminder to yourself and an aid to other students.