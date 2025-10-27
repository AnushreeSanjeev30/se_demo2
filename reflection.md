1. Which issues were the easiest to fix, and which were the hardest? Why?

Easiest fixes: The simplest issues were related to naming conventions, missing docstrings, and string formatting. These were straightforward since Pylint provided clear suggestions (e.g., converting getQty → get_qty or using f-strings instead of % formatting).

Hardest fixes: The harder issues involved dangerous default arguments, bare except blocks, and unsafe eval() usage. These required understanding the deeper implications on code behavior and security rather than just formatting adjustments.

2. Did the static analysis tools report any false positives? If so, describe one example.

Most warnings were valid, but one potential false positive was the “too many blank lines” (E303) warning. In some cases, extra spacing was used to visually separate function blocks for readability, yet PEP 8 considered it excessive. While technically correct, it did not affect functionality or code safety.

3. How would you integrate static analysis tools into your actual software development workflow?

Local development: Run tools like pylint, flake8, and bandit before committing code to catch syntax, style, and security issues early.

Continuous Integration (CI): Configure a CI pipeline (e.g., GitHub Actions or GitLab CI) to automatically run static analysis on each pull request. If issues are found, the build can fail or generate a detailed report for developers to review.

Pre-commit hooks: Use tools like pre-commit to automatically lint and format code before commits, ensuring consistent code quality across the team.

4. What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes?

Code quality: The code became cleaner, more maintainable, and compliant with PEP 8 standards.

Readability: Consistent naming, proper spacing, and meaningful docstrings made the functions easier to understand and navigate.

Robustness: Replacing unsafe patterns (like eval() and bare except) with safe, explicit handling improved security and reduced the likelihood of runtime errors.

Professionalism: The code now reflects best practices and would integrate smoothly into automated pipelines or collaborative projects.