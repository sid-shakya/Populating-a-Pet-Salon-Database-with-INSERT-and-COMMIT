# Populating a Pet Salon Database with INSERT and COMMIT

## Objective
This project fills a pet salon database with sample records using the INSERT command, then checks that each table holds the data I added. I used the ERD from my earlier design as the blueprint, so every record follows the relationships between customers, pets, groomers, services, and appointments. I finished by making the changes permanent with COMMIT, which saves a transaction to the database. Entering and saving data correctly is a basic database task, and it is the step that turns a design into a working system.

## Skills Learned
- Writing INSERT statements for parent and child tables in the correct order
- Matching values to the columns of each table, including the order of columns
- Using a subtype table (for example, individual or business customer) that shares a key with its parent table
- Adding date and time values to a table with TO_DATE
- Linking an appointment to a pet and a groomer, and linking appointment services with their prices
- Using COMMIT to save a transaction and checking the saved results with SELECT

## Tools Used
- Oracle Live SQL, named in the assignment (my screenshots were taken in Oracle FreeSQL at freesql.com)
- Generative AI, named in the assignment as ChatGPT (my reflection says I used Claude)
- Microsoft Word, named in the assignment for the solutions document

## Steps

### Part 1: Reference ERD
The assignment asks for the ERD from my earlier design. It shows the customer, pet, appointment, groomer, service, and appointment service tables, along with their keys and relationships.

![Ref 1: ERD from the earlier design, showing customer, individual and business customer, pet, cat, dog, appointment, appointment service, service, and groomer tables with their keys and relationships.](images/ref1.png)
*Ref 1: ERD from the earlier design, showing customer, individual and business customer, pet, cat, dog, appointment, appointment service, service, and groomer tables with their keys and relationships.*

### Part 2: Customer Table
I inserted six customer records, then ran a SELECT to display the table contents. The first screenshot shows the INSERT statements with the sysdate check. The second shows the table contents.

![Ref 2: INSERT statements for six customer records, followed by the sysdate check.](images/ref2.png)
*Ref 2: INSERT statements for six customer records, followed by the sysdate check.*

![Ref 3: Results of a SELECT on the customer table, showing six rows with customer ID, first and last name, phone, email, and customer type code.](images/ref3.png)
*Ref 3: Results of a SELECT on the customer table, showing six rows with customer ID, first and last name, phone, email, and customer type code.*

### Part 3: Individual Customer Table
I added referral source records for the three customers whose type code is IND. Each record uses the same customer ID as its row in the customer table.

![Ref 4: INSERT statements for three individual customer records, followed by the sysdate check.](images/ref4.png)
*Ref 4: INSERT statements for three individual customer records, followed by the sysdate check.*

![Ref 5: Results of a SELECT on the individual customer table, showing three rows with customer ID and referral source.](images/ref5.png)
*Ref 5: Results of a SELECT on the individual customer table, showing three rows with customer ID and referral source.*

### Part 4: Business Customer Table
I added business records for the three customers whose type code is BUS. Each record includes a business name and a tax ID.

![Ref 6: INSERT statements for three business customer records, followed by the sysdate check.](images/ref6.png)
*Ref 6: INSERT statements for three business customer records, followed by the sysdate check.*

![Ref 7: Results of a SELECT on the business customer table, showing three rows with customer ID, business name, and tax ID.](images/ref7.png)
*Ref 7: Results of a SELECT on the business customer table, showing three rows with customer ID, business name, and tax ID.*

### Part 5: Pet Table
I added six pets, two cats and four dogs, each linked to a customer. The pet records include the pet's name, species, breed, age, and owner.

![Ref 8: INSERT statements for six pet records, followed by the sysdate check.](images/ref8.png)
*Ref 8: INSERT statements for six pet records, followed by the sysdate check.*

![Ref 9: Results of a SELECT on the pet table, showing six rows with pet ID, name, species, breed, age, and customer ID.](images/ref9.png)
*Ref 9: Results of a SELECT on the pet table, showing six rows with pet ID, name, species, breed, age, and customer ID.*

### Part 6: Cat Table
I added declawed status records for the three pets that are cats. Each record uses the pet ID from the pet table.

![Ref 10: INSERT statements for three cat records, followed by the sysdate check.](images/ref10.png)
*Ref 10: INSERT statements for three cat records, followed by the sysdate check.*

![Ref 11: Results of a SELECT on the cat table, showing three rows with pet ID and declawed status.](images/ref11.png)
*Ref 11: Results of a SELECT on the cat table, showing three rows with pet ID and declawed status.*

### Part 7: Groomer Table
I added three groomers with an ID, first and last name, and phone number.

![Ref 12: INSERT statements for three groomer records, followed by the sysdate check.](images/ref12.png)
*Ref 12: INSERT statements for three groomer records, followed by the sysdate check.*

![Ref 13: Results of a SELECT on the groomer table, showing three rows with groomer ID, first name, last name, and phone.](images/ref13.png)
*Ref 13: Results of a SELECT on the groomer table, showing three rows with groomer ID, first name, last name, and phone.*

### Part 8: Service Table
I added three services with a name, price, and duration: full bath, haircut, and nail trim.

![Ref 14: INSERT statements for three service records, followed by the sysdate check.](images/ref14.png)
*Ref 14: INSERT statements for three service records, followed by the sysdate check.*

![Ref 15: Results of a SELECT on the service table, showing three rows with service ID, name, price, and duration.](images/ref15.png)
*Ref 15: Results of a SELECT on the service table, showing three rows with service ID, name, price, and duration.*

### Part 9: Appointment Table
I added three appointments. Each one has a date, a time, a pet ID, and a groomer ID. I converted the date text with TO_DATE.

![Ref 16: INSERT statements for three appointment records using TO_DATE for the dates, followed by the sysdate check.](images/ref16.png)
*Ref 16: INSERT statements for three appointment records using TO_DATE for the dates, followed by the sysdate check.*

![Ref 17: Results of a SELECT on the appointment table, showing three rows with appointment ID, date, time, pet ID, and groomer ID.](images/ref17.png)
*Ref 17: Results of a SELECT on the appointment table, showing three rows with appointment ID, date, time, pet ID, and groomer ID.*

### Part 10: Appointment Service Table
I linked each appointment to a service and recorded the price charged for that service.

![Ref 18: INSERT statements for three appointment service records, followed by the sysdate check.](images/ref18.png)
*Ref 18: INSERT statements for three appointment service records, followed by the sysdate check.*

![Ref 19: Results of a SELECT on the appointment service table, showing three rows with appointment ID, service ID, and service price charged.](images/ref19.png)
*Ref 19: Results of a SELECT on the appointment service table, showing three rows with appointment ID, service ID, and service price charged.*

### Part 11: Saving the Changes with COMMIT
After the inserts, I ran COMMIT to make the changes permanent, then checked the table again.

![Ref 20: COMMIT statement after the inserts, followed by the sysdate check and a SELECT on the appointment service table.](images/ref20.png)
*Ref 20: COMMIT statement after the inserts, followed by the sysdate check and a SELECT on the appointment service table.*

### Part 12: Reflection on Using AI
I used Claude for syntax help and to find errors. It was most useful for pointing out a missing value in an INSERT statement and small syntax mistakes, such as missing semicolons. It was also useful for generating sample names and pet data. I checked column names against my ERD before I accepted any change, and I rejected code that did not match what we covered in class.
