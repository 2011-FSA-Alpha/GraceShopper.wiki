# GraceShopper: Alpha

| Table of Contents |
|-------------------|
| [Norms](https://docs.google.com/document/d/1RZX_4oq9NPTqnFa1xD6Gb37yfqa_OBrQTm3jj2OSO4k/edit?ts=5ffc82de)             |
| [DB Schema](https://dbdiagram.io/d/5ffdd60b80d742080a3606c2)         |
| [Repo](https://github.com/2011-FSA-Alpha/GraceShopper)              |
| [Team](https://github.com/2011-FSA-Alpha/GraceShopper/wiki#team) |
| [Project Names Ideas](https://github.com/2011-FSA-Alpha/GraceShopper/wiki#project-name-ideas)|
| [Architecture](https://github.com/2011-FSA-Alpha/GraceShopper/wiki#architecture)|
| [Naming Conventions](https://github.com/2011-FSA-Alpha/GraceShopper/wiki#naming-conventions) |
| [Commit Convention](https://github.com/2011-FSA-Alpha/GraceShopper/wiki#commit-messages) |
| [Testing Style](https://github.com/2011-FSA-Alpha/GraceShopper/wiki#testing-style) |
| [Pre-Pull Request Workflow](https://github.com/2011-FSA-Alpha/GraceShopper/wiki#pre-pull-request-workflow)|

## Team
- Ned Brennan — nedbrnnn@gmail.com
- Morgan Hu — morgan.hu738@gmail.com
- Azriel Goldman — azmaster3000@gmail.com
- Ricky Rhodes — rickyarhodes@gmail.com

## Standups @ 11:15a
https://docs.google.com/spreadsheets/d/1RLD6lxyYgRVQynUPHA6cttJnjsQY4JfHe8xyXGOk48s/edit#gid=0
## Norms
https://docs.google.com/document/d/1RZX_4oq9NPTqnFa1xD6Gb37yfqa_OBrQTm3jj2OSO4k/edit?ts=5ffc82de
## Github Project Management
https://github.com/2011-FSA-Alpha/GraceShopper/projects/1
## Repo
https://github.com/2011-FSA-Alpha/GraceShopper
## Deployment
http://wallpapr.herokuapp.com/
## Database Schema 
- Diagram:  https://dbdiagram.io/d/5ffdd60b80d742080a3606c2

## Project Name Ideas:
- CODENAME: wallpapr
- Bigscreen

## Architecture
### Views
- NavBar
- Home page (AllProducts)
  - Body to show all the products
- Add item form (Admin privilege)
- User Home
- Single Product
- Shopping Cart
- Checkout
- Confirmation Page
- Login Page
- 404 Page
- Admin Dashboard

### Forms

- Add Product
- Login
- Update Item
- Update Profile
- Add User 
- Search (stretch goal) 

### Filters

- Price
- Date Added
- Most Relevant
- Image Size
- File Type
- Free vs. Paid
- Dominant Color (stretch goal)

## Standardization
### Naming Conventions:
	
- Components: PascalCase // eg. AllProducts
- Reducers: camelCase // eg. myStore
- Tests: type.spec.js // eg. AllProducts.test.js, myStore.test.js

### Commit Messages: 
- Semantic style — http://karma-runner.github.io/4.0/dev/git-commit-msg.html
- eg. `feat(add User model to database)`
-  what is being added(summary of what it does) - more details if needed.

### Testing Style: 

- Framework: Mocha
- Assertions: Chai
- Front-end: Enzyme
- Back-end: Supertest

Please write tests with the `expect` style in Chai
https://www.chaijs.com/guide/styles/#expect

#### Run a single test file:
`npx mocha ./client/components/OrderConfirmed.spec.js  --require @babel/polyfill --require @babel/register`

### Pre-Pull Request Workflow

- From current feature branch
1. `git stash`
2. `git pull origin master`
3. `git stash apply`
4. `git add <new feature>`
5. `git commit -m <commit message>`
6. `git push`
