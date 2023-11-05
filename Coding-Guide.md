# Coding Standards
Our project strictly follows a consistent code formatting approach, favoring readability and maintainability. We use 4-space indentation, limit lines to 80 characters for concise and clear code, and add blank lines for better organization within functions, classes, and code blocks. This deliberate formatting choice ensures a clear and easily comprehensible structure, contributing to a more maintainable codebase when printed.
### Code layout
Our project follows clear code formatting. We use 4-space indentation, keep lines within 80 characters for readability, and insert blank lines to separate sections. Printing the project reveals an organized and readable structure, making the code more manageable.

## Condition Style
1. `Clear and Readable Conditions`: Conditions are written with a focus on readability. We aim to make them clear and easily understandable to anyone reviewing the code.
2. `Use of Parentheses`: We employ parentheses around conditions, especially when they involve multiple logical operators. This helps to explicitly define the order of operations and enhances readability.
3. `Avoiding Complex Nested Conditions`: Where possible, we aim to avoid deeply nested or overly complex conditions. Instead, we break down complex conditions into simpler, more manageable parts. This helps to improve code readability and maintainability.
4. `Meaningful Variable and Function Names`: Meaningful names for variables and functions are used within conditions, making the purpose of the condition clearer without the need for excessive commenting.
5. `Consistency in Comparison Operators`: We maintain consistency in the use of comparison operators, using either '==' or '===' for equality checks based on the language's standards and project requirements.


## Milestone
This iteration focuses on two key milestones: providing users with detailed descriptions of selected comics and series for an enhanced experience, and implementing features for authenticated users to mark favorites and submit reviews, ensuring smooth interaction within the platform.


## Acceptance Criteria
1. All tasks were recorded on the [Project Board for Iteration 4](https://github.com/orgs/Marvel-Universe/projects/1/views/5).
2. Users can seamlessly navigate from the homepage to detailed descriptions of selected comics and series.
3. The displayed information includes relevant and detailed content about the chosen comics and series.
4. Authenticated users can mark their favorite series and comics.
5. Authenticated users are able to submit reviews for comics and series, and the functionality works as expected without issues.


## Style Checkers
`Pylint`: A widely used tool for checking Python code quality, often used for adhering to PEP 8 standards.

`Flake8`: Combines multiple tools including PyFlakes and pycodestyle to check code against PEP 8 and other style guides.

`Black`: A Python code formatter that reformats code to comply with PEP 8 standards automatically.