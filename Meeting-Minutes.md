***
## 16 Jan 22
Assessed every member's knowledge and skill. Decided on the technologies we will work with. Proceeded to set up github repo and teach some basic git as well as good version controlling practices. This included commiting, creating a branch and creating pull&merge requests. We then planned our work week.

**Skills**
- Gabe: Flask(Python), Bootstrap, Limited JS/HTML/CSS, Git
- Max: HTML/CSS/JS/Php, GitDesktop
- Minh: Python/Typescript, React, Docker, Git
- Mohamed: Python, Node JS, DB w/ Java
- Stefan: Python, Git
- Victoria: HMTL/CSS, PHP, Python, Bootstrap, Git

**Language**
- Python

**Technologies**
- DJango
- Bootstrap
- Unit Testing(TBD)
- Server(TBD-Github Services)

**Tasks**
1. Add github username(Mohammed,Gabe)
2. Add languages and Technologies(Max)
3. Add description(Victoria)
4. Meeting Minutes & Wiki(Gabe)
5. Install Django/Python(ALL)

**For Sunday**
1. Populate github with tasks and milestone
2. Make sure everyone has Django set up

## 21 Jan 22
Meeting with TA(Tarek): Described the overall idea behind the web store platform
1. There will be 2 separate entities: Admin and Client/User
2. Both can Sign-in or Sign-up and require a login page
3. The Admin can:
* * Add products to their store
  * Add pictures
  * Add prices
  * Add a description of their product
  * Remove products from their store
4. The Client can:
* * Browse product by names or categories
  * View the product and read the product details
  * Add a product to a cart
  * Change the quantities of a product within a cart
  * Remove products from cart
  * Proceed to a dummy payment(if we wish, we can maybe use shopify)
  * See dummy payment method
  * See the sub-total cost, shipping fees and taxes during dummy payment
  * View their order(s) after dummy payment
  * Cancel their order(s) after dummy payment
  * CANNOT have access shop admin privileges(cannot edit store)

## 23 Jan 22
Reviewed each members progress with learning and setting up Django. Minh included pre-commit hooks and a auto-formatter(Black). We then created our Kanban board and generated a total of 3 epics and 12 user stories for our 3 core features. We agreed to meet on Thursday night to proceed with our sprint planning for sprint 2.

## 27 Jan 22
Sprint 2 planning for 2 core features: mainly login, sign-in and sign-up page, create an admin and client DB model, and browsing features.
The next day we will meet the TA for sprint 1 review and sprint 2 planning. We will further plan for sprint 2 on Sunday.
* Ask TA for JSON data
* Ask TA for proper method of allocating sp for user stories/tasks/bugs

## 28 Jan 22
Meeting with TA(Tarek): Sprint 1 Evaluation 
* Shared Github link with the TA
* Had the TA look over the repository 
* We explained to the TA that we completed everything that was required of us for sprint 1 and that we started planning our sprint 2
* Got confirmation from the TA that the current progress made on our project is satisfactory 
* Got confirmation that we are allowed to use a predetermined list of products and corresponding product information as the products to be added to the store's inventory 

## 30 Jan 22
We decided to tackle the design of the system: 
* we generated a flowchart diagram for both the Admin and Client user logic
* we generated a database model for an admin, client, product, and cart db model
* we generated a MVC architectural diagram for our system

## 04 Feb 22
Meeting with TA
* Gave brief update of our work
* Consider further looking into CI(Django template? Travis?)

## 06 Feb 22
* Must add .yaml for CI pipeline into project
* Meet up with members during the week to tackle tasks
* Setup Home page and views
* Setup Django REST framework
* Issue: Who will route URLS (React or Django)?

## 13 Feb 22
* Gab: Tested
* Max: Search and Nav bar; Concerned with JSON data and Django
* Minh: CI pipeline pushed
* Mohammed: figure out bootstrap & React
* Stefan: Product page(set up with React+Bootstrap); Wants backend to run
* Victoria: Basic home page; Issues with setting up components into main
* Merge Minh's branch, merge Gabe's cleaned up branch, set up initial DB models, and make sure Home/Product/Category Pages

## 18 Feb 22
Sprint Closure and Review session with TA. Recapped on our progress in which we created a home page for the website. The user can browse by categories or name of a product. The product store and details have been created but require a bit more cleaning. The models for store admin/user and products have been created. We now need to focus on the store admin's ability to add/edit their stores, and include the purchase cart and checkout.

## 20 Feb 22
Sprint 3 Meeting: Due to midterms we won't work for this first week(except for Stefan). We will need to complete the login/sign-in pages and authentication, allow the store admin to add/edit products to their store, implement a shopping cart for the client and a dummy payment method. We will need to include some test cases into the CI pipeline towards the end. For the repo, we need to include some arch diagrams and add acceptance criteria for each user story.

## 27 Feb 22
Post midterm meeting: Stefan partially completed the product page. Gabe will work on documentation tasks. Minh will continue with the Udemy tutorials to complete the login/sign-in page(Gabe will working with him as well). Max and Stefan will finish implementing the product pages and implement the shopping cart(will require redux). Mohammed will join Stefan and Max on front-end tasks. Victoria will try to implement the payment page in parallel to the shopping cart(Mohammed will help out Victoria as well).

## 06 Mar 22
Completed architecture diagrams and user story acceptance criteria. We made progress on the shopping cart, product details and check out pages(frontend).  We will need Victoria to push her updates into "testing" branch. For this week will need to complete the DB diagram, and finalize the login/sign-up process, and include a new task to create a store admin dashboard.

## 13 Mar 22
Completed the product page. We have some issues with it, but those issues will be prioritized in the next sprint. We made progress on the shopping cart and checkout feature. We will need to focus on the store admin dashboard and including test cases for this week. We will meet up on Wednesday, 23 March to do our best to complete leftover features and by Thursday, 24 March we will perform an integration test.

For next sprint: Focus on making the front-end "prettier/cleaner", refactor the codebase and fix the search bar as well as any leftover issues/bugs.

## 18 March 22
Completed merging and integration on Thursday and had some issues concerning login/signup pages. We presented our work to the TA during the sprint review and did not get any negative feedback(so that's nice).

## 20 March 22
For sprint 4 we need to prioritize Store Admin dashboard(to edit their store) and Orders page(where clients can view and edit their orders). Another important priority is to fix the login/signup pages. Otherwise, we'll need to improve the search bar, fix the Pets category and have at least 10 test cases.

## 27 March
- Gab: No updates, planning to finish test cases this week
- Max: fixing search bar, needs help from stefan
- Minh: Tried to look up fixes for signup/login-> To keep it simple, follow Udemy course template
- Mohammed: Work on test cases with gab(this week)
- Stefan: Worked with Victoria on Orders page, and tried cleaning up product cart
- Victoria: same as Stefan

## 03 April
- Gab: wrote a few test cases, need latest models for client/order; Will write more test cases and create presentation
- Max: Not much, but looking for help from Minh on admin model
- Minh: Implemented sign-in/signup backend, pushed client model, missing front end component(Max can contribute)
- Mohammed: Write up test cases for front end(React)
- Stefan: Worked on Order model
- Victoria: Fixed PR from last night, needs Order model once Stefan is done
Orders page should display shipping information(total cost and shipping details, no need for listing products or product images)
- Order id
- Sub total
- shipping cost
- Tax
- Total cost
- cancel button( DELETE request?)