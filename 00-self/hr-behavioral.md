# HR & Behavioral

## HR Interview questions

### How do you explain technical things to non-technical people?

- I try to remove technical terms and replace them with simple ideas, real-life analogies, and outcomes that matter to them. I focus on what it does rather than how it works internally.

### What qualities are required for a software developer?

- Problem-solving ability.
- Strong fundamentals.
- Communicate clearly.
- Clean coding practices.
- Debugging mindset.
- Willingness to learn.
- Build reliable systems.
- Responsibility & ownership.
- Collaboration & teamwork.

### Any challenge have you faced recently?

#### Technical

One recent challenge was a crash in our school management app that only happened for some users. The error was "parent node does not exist," and the stack trace didn't point to any specific component.

After some investigation, I found it was happening when users turned on browser translation, which was common among parents. The translator modifies the DOM directly, for example by wrapping text in extra elements, so when our framework later tried to update those nodes, the structure it expected no longer existed.

AI tools gave fairly generic suggestions, so I confirmed the pattern through Stack Overflow discussions, then added targeted logging and traced the flow from the entry point until I found the exact component where it broke.

I fixed it by "wrapping the dynamic text in its own span element so the framework managed a stable node". After that, the crash stopped, and users relying on translation could use the app normally.

It taught me that when error messages are unclear, it helps to reproduce the exact user conditions and narrow things down step by step, instead of relying on one source for answers.

#### Non Technical

One challenge I've faced is explaining technical complexity and risks to non-technical stakeholders.

For example, we had a request to implement a new design. From a stakeholder's perspective, the UI changes looked relatively simple, so there was an expectation that the work would be completed quickly.

However, during analysis, we discovered that supporting the new design required significant changes to the underlying system. A relationship that was previously one-to-many needed to be converted to many-to-many, which impacted the database schema, backend APIs, frontend logic, and existing business workflows. It also required extensive regression testing to ensure existing functionality was not affected.

The challenge was helping stakeholders understand that while the visible UI changes appeared small, most of the effort was in the underlying architecture and validation. I explained the dependencies, risks, and impact in business terms rather than technical jargon and provided a phased timeline.

As a result, expectations were aligned, the team was given sufficient time to implement the changes correctly.

### What AI tools do you use?

- As a full stack developer, I use AI tools to increase my work productivity. I regularly use ChatGPT for debugging, architecture discussions, and understanding edge cases. For day-to-day coding, I use Cursor for frontend and backend implementation speed.

---

## Behavioral interview questions

### What is good day and bad day for you?

**_Good day_**: when I’ve solved a tricky bug or improved performance somewhere. I also enjoy days where I learn a new concept or share knowledge with teammates.

**_Bad day_**: A bad day would be when I’m blocked by an environment or dependency issue that’s out of my control. But I usually take those opportunities to investigate the root cause, document the problem, and find a workaround, so that it doesn’t affect future progress.
