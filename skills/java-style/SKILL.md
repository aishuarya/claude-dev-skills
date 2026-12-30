---
name: java-style
description: Write and format Java to the Google Java Style Guide. Use whenever creating, editing or reviewing any .java file.
---

# Java style (Google)

Full rules: [references/google-java-style.md](references/google-java-style.md). Read the matching section when unsure.
If the project already enforces another style, follow the project and say so.

## Check the Java version first

- `///` Markdown Javadoc needs JDK 23 or later. Below that, use `/** */`.
- Unnamed `_` needs JDK 22 or later.

## Source file
- UTF-8, spaces only. One top-level class, file named after it.
- Order: license, package, imports, class. One blank line between.
- No wildcard or module imports. Static imports first, then the rest, each in ASCII order.
- Keep overloads together. Order members logically.

## Formatting
- +2 indent, +4 or more for continuation lines, 100 columns.
- Braces on every `if`, `else`, `for`, `do`, `while`. K&R style.
- One statement and one variable declaration per line. Declare near first use.
- Break before operators; after assignment operators.
- `String[] args`, never `String args[]`. `long` literals end in `L`.
- Every switch is exhaustive. Switch expressions use `->`. Comment any fall-through.
- Modifiers in JLS order.

## Naming
- Classes `UpperCamelCase`; methods, fields, locals `lowerCamelCase`; packages all lowercase.
- `UPPER_SNAKE_CASE` only for deeply immutable `static final` fields.
- No `mName`, `name_` or `s_name`. Acronyms as words: `XmlHttpRequest`, `customerId`.
- Test classes end in `Test`.

## Practices
- `@Override` whenever legal.
- Never ignore a caught exception without a comment explaining why.
- Call static members through the class name. Do not override `finalize`.
- Javadoc on public and protected classes and members, except obvious ones and overrides.
  Start with a summary fragment such as "Returns the customer ID."
- `TODO: <link> - <explanation>`.

## Enforce
Run the formatter rather than hand-formatting. See the `quality-gate` skill.
