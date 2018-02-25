# Documentation
Documentation is key when creating a robust application. A week, month, year passes by... you will forget why you did what you did. Documentation also helps new hires or others that are helping out from other teams understand the code base.

## Notes 
- Flow caused a problem with jsDoc. However, **Documentation.js** has jsDoc and Flow working together. 
- I had to add a npm script to run docs. I am serving them up and I also had to set the `NODE_ENV` variable to `test, development or production`. In order to do this I had to write the npm script as so : `docs : "SET NODE_ENV=test&& documentation serve src/components/**"`. Notice the lack of a space between **test** and **&&**. If I put a space there the value for *NODE_ENV* would be `test `. A space would be after test, this caused an error in serving the documentation.