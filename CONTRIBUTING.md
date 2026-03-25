# Contributing Guidelines

Thank you for your interest in this project! Here are guidelines for contributing:

## Code Standards

- **Python PEP 8:** Follow Python style guidelines
- **Naming Conventions:**
  - Variables: `snake_case`
  - Classes: `PascalCase`
  - Constants: `UPPER_SNAKE_CASE`
  - Functions: `snake_case`

- **Documentation:**
  - Add docstrings to all functions and classes
  - Use the following format:
  ```python
  def function_name(param1: type) -> return_type:
      """
      Short description.
      
      Parameters:
      -----------
      param1 : type
          Description of param1
      
      Returns:
      --------
      return_type : Description
      
      Example:
      --------
      >>> function_name(value)
      """
  ```

- **Comments:**
  - Add comments for complex logic
  - Keep comments updated with code changes
  - Use `# TODO:` for incomplete work

## Notebook Guidelines

- Clear cell organization with markdown headers
- Use consistent variable naming
- Include explanations for each significant step
- Always include example outputs or visualizations
- Keep notebooks readable and not too long

## Committing Changes

- Use meaningful commit messages
- Format: `[Module] Brief description`
- Examples:
  - `[Module1] Add data loading functions`
  - `[Module2] Fix Keras model compilation`
  - `[Docs] Update README with setup instructions`

## Pull Request Process

1. Create a branch: `git checkout -b feature/your-feature-name`
2. Make your changes
3. Test your code
4. Commit with clear messages
5. Push: `git push origin feature/your-feature-name`
6. Create a Pull Request with description

## Reporting Issues

- Be specific about the problem
- Include error messages and stack traces
- Provide steps to reproduce
- Include environment details (OS, Python version, etc.)

## Questions or Support

Refer to the README.md for setup instructions or contact your instructor.

