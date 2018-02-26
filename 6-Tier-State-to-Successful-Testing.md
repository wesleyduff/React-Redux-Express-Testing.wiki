# 6 stages of successful testing

- Static Analysis (flow)
- Unit Testing ( Jest, Enzyme - shallow)
- Integration Testing ( Jest, Enzyme - mount, event driven : clicks, changes….)
- Ui Testing | e2e (chromeless and AWS Lambdas)
- Performance Testing | Artillery.io 
- Accessibility Testing | Google Lighthouse

## How what to test :
Write your tests as if you are the user 
Write tests for anything that is NOT static. Write tests for only things that will change 
How : when writing tests, maintain as real world interactions as possible. You can test a click handler by calling the function, but we should simulate the click with enzyme and verify the changes take effect as expected. Not testing the connection is the problem. Example : the bind to “this” in the constructor. We might have tested the click handler and thought all was ok, but in reality the bind or “the connection” could be removed and the click functionality would then be broken. The tester would not know there was a problem. 

## How what to Accessibility Test : TBD
We should pay close attention to accessibility. Testing accessibility for a healthcare site should become part of our code review - TBD 
- Google LIghthouse - in review


## How what to Performance Test : TBD
Performance testing is something that comes when there is a problem. We should be testing performance at the end of every story and during code reviews. - TBD
- Artillery.io - in review


## Why unit test?
- Catch regression 
- Making changes, you can be confident you didn’t break something 
- Confidence when changing code
- Easily testable code is usually better code
- Every change must be intentional 
-- You can’t just change something and say .. oh look it worked 
-- If you break the test then fix your code or fix the test, whichever is the right course of action 
- Bragging rights for 100% code coverage
- You unit test for yourself. To be confident in your code. Unit testing is not the end of testing but just a small part 





## WHY? jsDocs (documentation), Flow, Jest, Enzyme and Chromeless

### Why jsDocs (documentationJS) :  automated documentation
- Automate our documentation while adding structured NON-code-smell comments to our methods
- Allow a high level overview of the application
- jsDocs is well documented
- Easy to get started with very little overhead
- Revisit your code weeks, months or years later and get a good understanding of where you left off


### Why Flow :  static analysis
- Static analysis can cover 100% of your code 
- Provides a form of built in documentation 
- Catches incorrect assumptions (strings, objects etc.. example: string as a number when it should be a number )
- Refactoring becomes safe and easier
- Flow is the standard for react
- Very hard to get runtime exceptions





### Why JEST : Unit Testing | Integration Testing
- Built by Facebook (creators of React )
- Great documentation
- Heavy user base (lots of answers on the web to search) 
- Built on top of Jasmine. 
- Built in mocking ability
- Build in code coverage with Istanbul 
- Easy to test promises
- Easy to test and integrates well with Enzyme


### Why Enzyme : Unit Testing | Integration Testing
- Written by Airbnb (respected company)
- Higher level of abstraction above react
- You can do all of this with react but it is a helper to write less code
- Officially approved by the React Team
- Documentation is very good
- Easy for anyone with JavaScript experience to get in and start writing tests 
- Rich ecosystem around enzyme. Lots of questions have been answered and easy to find help


### Why Chromeless : UI Testing | e2e
- JavaScript based, just like the rest of the app
- NPM module, easy to add and configure to project
- Integrates well with Jest 
- Great documentation
- Easy to get started
- Offload testing workload to an AWS lambda to free up Jenkin builds or dev machines.



*Random notes*

TDD
React components 
Build component : return default empty object so we can run TDD (maybe make this into a snippet
Load component and make sure no errors arise 
Check for necessary DOM elements by using enzyme shallow
We should never use mount for TDD. Sub components should have their own tests 
Pass in props and check to make sure the component renders as expected and if there is state that the state is as expected. Also errors should render with the right props passed in
Test thunks with nock. Make sure the data that comes back is mocked out and the actions are dispatched as expected 






Random notes : 
====
Tier 0 : static analysis 
 Flow
Type checking : catch errors during coding
Why use flow? 
Static analysis can cover 100% of your code 
Provides a form of built in documentation 
Catches incorrect assumptions (strings, objects etc.. example: string as a number when it should be a number )
Refactoring becomes safe and easier
Flow is the defacto standard for react
Very hard to get runtime exceptions
 JsDoc
documentation : come back to code a week, month or year later and documentation is waiting for you

Tier 1 : unit testing 
 TDD component testing 
enzyme and jest 
Use shallow to make sure component loads 
Use shallow to check for props that have been passed and elements are showing as expected 
Pass props into component and use shallow to check that the prop is present
Test proper state change 
Possibly have state logic in a different file that can be loaded. This allows us to test basic JavaScript functions without having to use shallow to load a component and test the state. We can just test basic functions which leads to writing tests in an easier fashion and easy test writing means more devs will write tests 
TDD component : the component should be created first but only render a default empty object 
Initial failing test 
Write a test that loads the component and check for your first element that should be present (according to requirements)
Make test pass 
Continue moving forward till all props, state changes and elements are accounted for.
 
Tier 2 : Integration testing 

Tier 3 : ui testing (e2e) 


Videos of note : 
Examples of testing react components | events and others 
https://youtu.be/8Ww2QBVIw0I


