# Google Java Style Guide – Overview and Relevance to the Project

The Google Java Style Guide is a widely adopted set of conventions that ensures Java code is consistent, readable, and maintainable across teams and projects. By following it in our referee management system, we ensure that all contributors write code in a unified way, making collaboration smoother and reducing friction during reviews and debugging.

## Key aspects relevant to our project:

***

### 1. File and Class Structure

- One top-level class per file, named identically to the file.
- Package naming uses all-lowercase (e.g., com.caba.caba-pro).
- Class and interface names use UpperCamelCase (e.g., RefereeService, AdminController).
- Constants are written in CONSTANT_CASE.

***

### 2. Formatting and Layout

- Indentation: tabs (4 spaces).
- Line length: maximum of 150 characters per line, improving readability.
- Braces: K&R style – opening braces are at the end of the statement (not on a new line). Example:

```
if (isAssigned) {
    assignReferee();
} else {
    notifyAdmin();
}
```

- Blank lines are used sparingly to group logical sections, avoiding clutter.

***

### 3. Naming Conventions

- Methods and variables use lowerCamelCase (e.g., createGame, refereeList).
- Booleans are named with prefixes like is, has, should (e.g., isAvailable, hasPaymentPending).
- Avoids abbreviations, preferring descriptive names for clarity (tournamentRepository instead of tRepo).

***

### 4. Comments and Documentation

- Making many comments is not prioritized because the code is usually done together with the team.

***

### 5. Programming Practices

- Annotations: placed on their own line (e.g., @Override above the method signature).

***

### 6. Consistency and Readability

- Prioritizes readable over clever code. For example, when assigning referees or calculating payments, code should be written in a straightforward, understandable way.
- Consistent ordering of class members: constants, fields, constructors, methods, inner classes.

***

### Why It Matters for Our Project.

Since our referee management system involves multiple components (controllers, services, repositories, security, and frontend integration with Thymeleaf), following the Google Java Style ensures:

- Ease of collaboration: everyone reads and writes code in the same style.
- Faster onboarding: new developers can quickly understand the codebase.
- Maintainability: consistent formatting reduces the risk of errors and makes debugging simpler.
- Professionalism: demonstrates adherence to industry-standard practices, which is important for long-term sustainability.