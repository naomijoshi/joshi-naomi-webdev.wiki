Health insurance website - Customer can get quotes, search for disease symptoms, submit an application for health insurance, buy insurance after approval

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

# Use Case 2


# Use Case 3


# Use Case 4


# Use Case 5


# Use Case 6