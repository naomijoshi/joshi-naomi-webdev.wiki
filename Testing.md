Health insurance website - Customer can get quotes, search for disease symptoms, submit an application for health insurance, buy insurance after approval
# Link to youTube description [https://youtu.be/iVFZlQ-sUik](https://youtu.be/iVFZlQ-sUik)

* CUSTOMER(user who can buy health insurance, get quote for products, CRUD on application/policy): alice/alice 
* APPROVER(approves/rejects the insurance application submitted by a user): bob/bob 
* ADMIN(CRUD on user,products,policies): admin/admin
* ANONYMOUS USER (can get quote and search for symptoms of any disease)

### Login as Alice
After logging in as alice, the user dashboard can be scene with a tab for My applications and My policies. My applications consists of submitted applications for health insurance and My policies consists of approved application which are now converted to policy. Header has Get Quote, Check symptoms, logout and dashboard nav links. Sidebar has profile information

### Login as Bob
Bob is an approver of the health insurance applications.. After logging he can see the dashboard with 2 tabs of - Applications to be approved (which are submitted by users like alice) and Already approved applications by Bob( Now called policies). Header, sidebar same as other user

### Login as admin
Admin dashboard is visible after admin login. The sidebar has 2 more nav links called 'Manage Products' and 'Manage Users'. These 2 links lets the admin perform CRUD on products(health insurance plans) and all users. The dashboard also has all the policies and application submitted by any user. Admin can also perform CRUD on applications and policies

# Use Case 1
1. Login as alice
2. Click on submit new application
3. Choose **yes** to get quote (check products available) or **no** to continue filling the application
4. Fill all the details in the form(name, health plan to buy, payment freq) and click on NEXT.
5. Reach step 3 and click submit.
6. If alice does not have her profile complete (phone,address,DOB and gender), there will be a message to ask her to complete the profile first.
7. Otherwise, a success message will appear. Click on **Go to sign the document** 
8. You will be redirected to 3rd party DocuSign page to sign the application document generated. (3rd party API integration)
9. After signing the document you will be redirected to the dashboard and can see the new application submitted as a blue toggle

# Use Case 2
1. Bob logins in as approver
2. Dashboard has a list of Applications he needs to approve
3. Click on the first application (collapsable list)
4. Details of the applications opens up like name, product details
5. Click on **Approve application** 
6. The application is deleted from that section and moves to **My approved application**

# Use Case 3
1. Alice wants to change the health plan she applied for.
2. Login as alice/alice
3. Click on **My policies** tab
4. List of her policies appear. Click on the policy bar (collapsable list)
5. Details open up, Click on **Update Policy**
6. Redirected to application page. Click on No, continue with application.
7. The policy is pre populated in the application form. It can be edited and submitted again.
8. Any update to the policy requires approval again so this policy will be again converted to application and will be visible in **My applications** tab on the dashboard

# Use Case 4
1. Login as admin
2. Sidebar has 2 new links **Manage Users** and **Manage Products**
3. Click on **Manage Users**. An admin only page opens up with all the users shown in a table
4. Click on the filter on the top right-hand side to filter the users based on their roles
5. Click on + to add a new user
6. Click on cog to Edit or Delete existing user
7. Delete any normal user/customer will also result in deleting all their applications and policies

# Use Case 5
1. Login as admin
2. Sidebar has 2 new links **Manage Users** and **Manage Products**
3. Click on **Manage Products**. An admin only page opens up with all the products shown in a table
4. Click on + to add a new product
5. Click on cog to Edit or Delete existing product

# Use Case 6
1. Anonymous user(and all logged in users) use case
2. Anonymous user - Click on **Get Quote** button on the website main login page
3. Recommendation page will open up. Answer 3 questions on the screen and click on **Get Price**
4. All the products available to buy are shown on the next page.
5. Click on **buy**. Anonymous user will be redirected to login page, Logged in users will be taken to new application page

# Use case 7
1. Anonymous user(and all logged in users) use case
2. Anonymous user - Click on **Click to check symptoms** button on the website main login page
3. Symptoms page will open up with a search bar.
4. Type the illness or condition you want to check the symptoms of Eg. Flu, Malaria
5. All the Symptoms of the illness will be populated on the screen as a list (powered by 3rd party Health Graphic API)
6. Click on **Back** to go back