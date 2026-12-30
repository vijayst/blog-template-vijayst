---
slug: single-responsibility-rule-or-trap
title: "Single Responsibility: Rule or Trap?"
description: Does your function really do just one thing? Explore the pros and cons of the Single Responsibility Principle and avoid over-engineering.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-07-11T15:13:12.844Z
updatedTime: 2026-07-11T15:13:12.844Z
chatId: fa100b19-0cfc-4402-8723-c1c95b9bbfa6
redirects:
  - fa100b19-0cfc-4402-8723-c1c95b9bbfa6
---
"If your function does more than one thing, you're wrong."

That statement is a hardline paraphrase of the Single Responsibility Principle (SRP), famously championed by Robert C. Martin (Uncle Bob) in *Clean Code*. It is a quote that strikes fear into the hearts of junior developers and sparks endless debates in code reviews.

While the sentiment is an excellent **heuristic** (a rule of thumb) for writing maintainable software, taking it literally as an absolute law can lead to some messy, over-engineered code. Here is the reality of why the statement is powerful, but also where it falls apart.

### Why the statement is usually right

There is a reason this advice became a dogma in the first place. Functions that adhere to the "one thing" rule are generally a joy to work with.

**1. Readability**
Functions that do one thing are easy to name. If a function is named `calculateTotal()`, any developer knows exactly what to expect when they call it.
Conversely, if you have a function named `calculateTotalAndSaveToDatabaseAndSendEmail()`, you are lying to the reader. The complexity of the name implies the complexity of the logic lurking inside.

**2. Testability**
This is the most practical benefit. If a function does three things and the third thing fails, you have to set up the environment and mock data for the first two things just to test the third.
If a function does one thing, you can wrap a unit test around it in seconds. You don't need a database connection to test a math function.

**3. Reusability**
Small, single-purpose functions are like Lego bricks. You can combine `calculateTax()`, `applyDiscount()`, and `formatCurrency()` to build a checkout flow. Later, you might reuse `calculateTax()` in an invoice report.
Large, multi-purpose functions are like a glued-together sculpture. If you need the bottom half of the logic somewhere else, you are out of luck.

**4. Debugging**
When a 200-line function breaks, you have to play detective to find exactly which line caused the crash. When a 5-line function breaks, the bug is usually staring you right in the face.

### Why the statement is "wrong" (or incomplete)

The problem with the quote isn't the intent, it's the definition of **"one thing."** This concept is subjective and depends entirely on the level of abstraction.

**The Level of Abstraction Trap**
Consider a function like `processUserLogin(user)`. Technically, this function does many things:
*   It sanitizes the input.
*   It hashes the password.
*   It queries the database.
*   It sets a session token.
*   It logs the event.

Is this doing "one thing"? Yes. At a high level of abstraction, it is performing the **login flow**.
If you strictly followed the "one thing" rule to the letter, you might break this into 20 separate functions. Suddenly, your code becomes unreadable "trampolining," where a developer has to jump through ten different files just to read a simple sequence of events.

**Performance Considerations**
In the world of high-performance computing, game development, or embedded systems, function call overhead matters. Sometimes, doing three math operations inside a single loop is significantly faster than calling three separate functions inside that loop. Sometimes, "doing more than one thing" is a necessary optimization to keep the frame rate up.

**The Absurdity of Over-engineering**
Beginners often take this advice to the extreme, fracturing code until it becomes nonsensical.

```csharp
public int Add(int a, int b) { return a + b; }

public int Multiply(int a, int b) { return a * b; }

public int Calculate(int a, int b)
{
    int sum = Add(a, b);
    return Multiply(sum, 2);
}
```

This is absurd. The function body has become shorter than the signature Sometimes, keeping logic together makes more sense than fracturing it for the sake of a rule.

### The Verdict

The sentiment is **correct**, but the phrasing is too dogmatic.

A better way to think about it is this: **"A function should have one reason to change, and all of its code should contribute to a single, clearly defined goal at that level of abstraction."**

If your function validates the input, saves the data, and *then* updates the UI, you are likely doing too much—you have mixed validation rules with persistence logic with UI logic.

But if your function saves the data (which involves opening a connection, executing a statement, and closing the connection), that isn't "doing three things." Those are simply the details required to do "one thing."

**Summary:** If you use the rule to simplify complex logic, you are a disciplined developer. If you use the rule to justify splitting a 5-line function into 3 nested classes, you are creating a mess. Use the principle as a guide, not a judge.