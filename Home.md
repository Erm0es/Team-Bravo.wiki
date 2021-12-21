# Welcome to the Team-Bravo wiki!

## Team Agreements

### Meetings / Times / Time-boxing:
* Workdays 09:00 - 16:00
* Meetings every workday 09:00
* Pre-planning / Sprint Zero meetings takes as long as needed (max time-box?)
* When sprint has started: Daily stand-ups 09:00 - 09:15
* We respect established time-boxes

### Definition of Ready:

To enter “To Do” / “Ready for development” PBI’s has to be:

1. Refined according to agreements so that everyone agrees and understands what should be done -- see User Stories “Best Practice”

1. Prioritized

1. Estimated

1. Acceptance criteria defined

### Definition of Done:

To enter “Done” PBI's has to be:

1. Structured according to
1. agreements on “Best Practice”

1. Reviewed

1. Tested in accordance with Acceptance Criteria

1. Documented / commented

### Best Practice:
**HTML**

1. Use Meaningful Title Tags
1. Use Descriptive Meta Tags
1. Use Divs to Divide Your Layout into Major Sections
1. Bad Practice: Inline Styles
1. cC

**CSS (Sass)**

1. Sass file for every element
1. Meaningful and descriptive tags and names
1. cC

**JavaScript**

1. Use english
1. Call things by their name — easy, short and readable variable and function names
1. cC
1. Avoid globals
1. Comment as much as needed but not more
1. Use shortcut notation when it makes sense
1. Modularize — one function per task
1. Avoid heavy nesting
1. Add functionality with JavaScript, don’t create too much content
1. One function per task, till exempel: En funktion som skall skapa en meny (createMenu) skall bara skapa själva menyn och inte hämta bilder. Då skall funktionen createMenu kalla på funktionen createPicture(), om menyn behöver bilder

**User Stories / PBI’s**

1. As a <user> ->
I want <action / functionality> ->
(So that I can <goal, benefit, value>).

1. According to INVEST:

**Independent**

You want user stories to be independent of each other so you can freely move them around your product backlog as priorities shift.

**Negotiable**

You lay down the details of a user story in collaboration between your customer and the team that’ll implement it. This collaboration includes negotiating the scope: what the implementation will and won’t include.

**Valuable**

A good user story has value to the customer (which may be an internal user). Without that value, there’s no point in putting any effort into the story.

**Estimable**

If you can’t estimate a story, it means you don’t yet understand the scope well enough, or the scope is too big to estimate easily. You don’t need exact estimates, but when you can estimate a story it’s also more negotiable. Plus you’ll be able to differentiate between valuable low effort and not so valuable high effort stories.

**Small**

You want the effort to implement a user story to be small. At  most a few weeks (by one person), though many teams use ‘a few days’ as their limit. Smaller stories are easier to estimate. Big stories are harder to estimate, and thus less negotiable.

**Testable**

If your customer, in collaboration with and helped by the implementing team, can’t tell you how to verify you’ve implemented what s/he wants, you haven’t created enough clarity about the story yet. Writing down the acceptance criteria, also known as specification by example in BDD, before implementing the story, makes a team more productive by avoiding rework as a result of misunderstandings

Source: [Wikipedia](https://en.wikipedia.org/wiki/INVEST_(mnemonic))