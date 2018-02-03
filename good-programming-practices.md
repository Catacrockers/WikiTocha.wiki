# Good programming practices

Here are some good programming practices, general for any languages, that stick to the big 3 premises in software development:

- Safe from bugs
- Easy to understand
- Ready for change

## 1. Static Checking

Static checking provides bug detection before runtime, like wrong types, sintaxis and structure. Many IDEs provide good tools for static checking, which saves a lot of time in writing code. You can check a good group of them in the following list categorized by program language:

* https://en.wikipedia.org/wiki/List_of_tools_for_static_code_analysis

## 2. Code Review

Code review is the practice of checking and discussing  code written by others. The main purpose is improving the code quality by finding bugs, making the code clearer, anticipating problems, checking consistency with style standards, etc. 

Also another goal of code review is improving the programmer by learning and teaching each others. It is a way of conversation between programmers using the code review as context.

Some concepts to have in mind when reviewing code are:
- **Don't repeat yourself**: avoid duplicated code, DRY the code out
- **Put comments where needed**
- **Have one purpose for each variable**
- **Use good names**: take your time to thing good names for methods, classes, variables. Names should describe precisely what the code does so you don't need comments.
- **Don't use global variables**
- **Methods return results rather than printing them**
- **Use whitespace for readability**

## 3. Testing

Writing tests is a very hard task but makes code a lot safer. The goal of testing is to **make the code fail**, find bugs in order to fix them.

A good way of development can follow these steps:
1. Write a specification for a function
2. Write tests that cover that specification
3. Write the code. If it passes the tests you are done.







