We need to design our test cases to check each equivalence partition and boundary condition.

Currently we have two classes: User class and Product class.

User class is django built in class and has several methods and fields need to be checked by our test cases.

username field requires a max length of 150 characters, so a length more than 150 should be invalid partition, and less than 150 should be valid partition.

password field could contain arbitrary length of any characters, so all inputs are in valid partition.

login method should be successful if inputs are valid and match a record in the database.

signup method should be successful inputs are valid and do not have a match to existing record in the database.



Product class is customized class and has several methods and fields need to be checked by our test cases

name field requires a max length of 100 characters, so a length more than 150 should be invalid partition, and less than 100 should be valid partition.

username field should have the same as username in User class.

price field has a valid range from 0.0 to 1000000.0. Any price between will be in valid partition. Boundary conditions at 0.0 and 1000000.0 should be in invalid partition and need to be checked.

description field requires a max length of 200 characters, so a length more than 200 should be invalid partition, and less than 200 should be valid partition.

add product method should be successful if the product fulfills the requirements of product fields, otherwise rejects post 

delete product method should be successful if the product selected exists, otherwise rejects post


The boundary conditions for signup/login are as following:
Password: maxlength="30"
Email: maxlength="30

The boundary conditions for product class are as following:
name (book name): maxlength = "100", minlength="1"
price : non netagtive
 

 