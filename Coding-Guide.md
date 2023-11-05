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


## Naming Convention
1. Python Files:
* Use lower case letters only
* separate words with underscores
* Be descriptive of the file’s purpose
2. Class name:
* Use CamelCase for class names.
* Start with a capital letter.
* Be descriptive of the class's purpose.
3. Function, Method and Variables Names:
* Use lowercase letters with words separated by underscores.
* Be descriptive of the function or method's purpose.



## Docstring style



## Type hints
### Benefits of Using Type Hints in Our Python Project

- **Improved Code Readability:** Type hints make our code more self-explanatory, helping developers quickly understand the expected types of variables, function arguments, and return values.

### Example: Adding Type Hints to a Python Function

Consider the following Python code as an example of how to add type hints to a function to enhance code readability and maintainability:

### Handling HTTP GET Requests in Homepage View

```python
def get(self, request: HttpRequest) -> HttpResponse:
    """
    Handle HTTP GET requests for the homepage view.

    Parameters:
        request (HttpRequest): The HTTP request object.

    Returns:
        HttpResponse: The HTTP response containing the rendered homepage template.

    This method handles GET requests to the homepage view. It retrieves characters, comics, and series based on the 'get_search' query parameter, if present, and populates the context for rendering the homepage template.
    """
```

## Style Checkers
`Pylint`: A widely used tool for checking Python code quality, often used for adhering to PEP 8 standards.

`Flake8`: Combines multiple tools including PyFlakes and pycodestyle to check code against PEP 8 and other style guides.

`Black`: A Python code formatter that reformats code to comply with PEP 8 standards automatically.