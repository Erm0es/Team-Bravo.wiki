
# Welcome to the Team-Bravo wiki!
Click ```Pages``` over to the right (Desktop) for a navigation menu

Note: This would benefit from being prioritized with regard to what's most important

## Team Agreements on Best Practice

### First and foremost:
* #### Work is not everything = aim for a healthy work-life balance

***

### Communication / Meetings / Times / Time-boxing:
* Workdays 09:00 - 16:00
* Meetings every workday 09:00 except for days when lectures start 09:00 
* Pre-planning / Sprint Zero meetings takes as long as needed (max time-box?)
* When sprint has started: Daily stand-ups 09:00 - 09:15
  * With direction from Scrum Master, everyone in the team goes through:
    * What you've accomplished since last meeting
    * What are you working on until next meeting?
    * What is getting in your way or preventing you from doing your job?
  * Everyone respects decided time-box
  * Scrum Master directs discussions regarding other technical questions to meetings outside of the stand-up time-box
* We respect established time-boxes as far as possible / is reasonable
* If something comes up that means we cannot respect time-boxes we notify team in advance, in the teams' Discord channel
* Try to time-block group assignments so as to have AT LEAST a 5 minute break after 60 minutes of work
* Try to use breaks wisely e.g. do something that gives you energy and a clearer mind – walk, get some fresh air, streak across your neighbours' lawn, etc.
* We have at least a 45 minute lunch break
* When unsure refer to this wiki and/or ask a colleague

***

### Technical – apps, frameworks, etc.
#### Communication
* We do text and voice chat on our channel on _Discord_  
  * If there is alot of background noise we try to show respect by muting or using Push To Talk
* _Teams_ for meetings with teacher / mentor
* _Slack_ for communicating in text with teacher / mentor

#### Code
* Integrated Development Environment (IDE): Visual Studio Code (VSC)
  * Extensions:
    * _Prettier_ with default settings (80 characters / line, 2 space indentation)
  * Frameworks / libraries:
    * node.js (Runtime)
  * Source control: _Git_

#### Project management / overview
* GitHub Projects
* FigJam

#### Mock-ups & Design
* FigJam (WBS)
* Whimsical (wireframing)
* Figma (design)

***

### Naming
#### Project management / overview  
* Branches - "ticket-[GitHub task number]"
* Pull requests - GitHub default i.e. "Ticket [GitHub task number]"

#### Code
* BEM-inspired camelCase = section(in fact, "Block") ElementModifier, i.e. eventsHeaderContainer, eventsContainer

***

### Product Backlog Items / PBI’s
PBI's are established in Sprint Zero / pre-planning meetings with regard to the Product Owner's (PO) declared requirements. Dependencies, prioritization and further refinement of PBI's is the responsibility of the PO in cooperation with rest of team.

PBI's are formulated as _User Stories_:
* As a [user category], I want [action / functionality], so that I can get / have [goal, benefit, value].

PBI's are made clear and testable by defining _Acceptance Criteria_:
* _Given_: The user is in some kind of context  
_When_: The user makes some kind of action  
_Then_: Desired outcome takes place

* PBI's should, as long as it's reasonable, be defined with regard to INVEST ([Wikipedia](https://en.wikipedia.org/wiki/INVEST_(mnemonic))):

  * **Independent**  
You want user stories to be independent of each other so you can freely move them around your product backlog as priorities shift.

  * **Negotiable**  
You lay down the details of a user story in collaboration between your customer and the team that’ll implement it. This collaboration includes                   negotiating the scope: what the implementation will and won’t include.

  * **Valuable**  
A good user story has value to the customer (which may be an internal user). Without that value, there’s no point in putting any effort into the story.

  * **Estimable**  
If you can’t estimate a story, it means you don’t yet understand the scope well enough, or the scope is too big to estimate easily. You don’t need exact estimates, but when you can estimate a story it’s also more negotiable. Plus you’ll be able to differentiate between valuable low effort and not so valuable high effort stories.

  * **Small**  
You want the effort to implement a user story to be small. At  most a few weeks (by one person), though many teams use ‘a few days’ as their limit. Smaller stories are easier to estimate. Big stories are harder to estimate, and thus less negotiable.

  * **Testable**  
If your customer, in collaboration with and helped by the implementing team, can’t tell you how to verify you’ve implemented what s/he wants, you haven’t created enough clarity about the story yet. Writing down the acceptance criteria, also known as specification by example in BDD, before implementing the story, makes a team more productive by avoiding rework as a result of misunderstandings  

***

### Commits  
Try using "atomic commits", that is, try to commit often enough – **frequently = better** – so that you can neatly summarize the commit in one clear message
For further explanation and examples, see:  
https://curiousprogrammer.dev/blog/why-i-create-atomic-commits-in-git/  
https://www.aleksandrhovhannisyan.com/blog/atomic-git-commits/#3-atomic-commits-make-it-easier-to-complete-larger-tasks

***

### Branching
In order from earlier to later in development process:
1. One branch per Issue

1. (For larger projects: one development / testing branch)

1. One production branch

***

### Definition of Ready:

To enter “Ready for development”, PBI’s has to be:

1. Refined according to [Best Practice: PBI's](https://github.com/Erm0es/Team-Bravo/wiki#product-backlog-items--pbis)

1. Split up Dependencies i.e. an item dependent items needs to be made and included together in sprint planning

1. Estimated

1. Prioritized

***

### In Progress:

1. Work In Progress (WIP) Limit: 1 sprint item per person

***

### Definition of Done:

To enter “Done”, PBI's has to:

1. Be structured according to agreements on “Best Practice”

1. Have 2 completed reviews + approvals by at least 2 reviewers other than assignee

1. Be tested in accordance with Acceptance Criteria by at least 2 testers other than assignee

1. Be Documented / commented in accordance with Best Practice

1. Have a pull request connected to the Issue

1. Be merged by someone else than assignee

** 1. Go through PBI's once more to see to that they are clear for everyone. They should be understandable and testable. Testable - link wireframe on whimsical. ** 

***

### HTML, CSS, Javascript:

#### General
1. Use english when documenting code
1. Document code only as much as needed – i.e. some simpler functions are self-explanatory

#### HTML
_Bad Practice: Inline Styles_

Use:  
1. Semantic HTML
1. Meaningful title tags
1. Descriptive meta tags
1. Divs and <section> or whatever fits best, to divide your layout into major sections

#### CSS (Sass)
1. Sass file for every HTML section
1. Meaningful and descriptive tags and names

#### JavaScript
1. Call things by their name — easy, short and readable variable and function names
1. Avoid globals
1. Use shortcut notation when it makes sense
1. Avoid heavy nesting
1. Add HTML functionality with JavaScript, don’t create too much content
1. Separation of concerns
1. Modularize -- split functions into modules
1. One function per task (aka _single responsibility principle_), i.e.: A function used to create a menu (createMenu) should create only the menu itself – not render pictures. If there's a need for pictures you can for example call the function createPicture() inside of createMenu().

***

**Directory & file structure (placeholder / mock-up)**
```
project
│   README.md
│   file001.txt    
│
└───folder1
│   │   file011.txt
│   │   file012.txt
│   │
│   └───subfolder1
│       │   file111.txt
│       │   file112.txt
│       │   ...
│   
└───folder2
    │   file021.txt
    │   file022.txt
```
