                                             Initial Deliverable - Team ABC



# Ethan Frizzell
## Specification <br>
## Event Tables <br>
## Use Case Diagram <br>
## Use Case Description <br>
## Add <br>
## Delete <br>
## Edit <br>
## Find <br>
## Filter <br>
## Validates <br>
## Prototype Designs <br>
## Sequence Diagram <br>
# Luke Lydiatt
## Specification <br>
## Event Tables <br>
## Use Case Diagram <br>
## Use Case Description <br>
## Add <br>
## Delete <br>
## Edit <br>
## Find <br>
## Filter <br>
## Validates <br>
## Prototype Designs <br>
## Sequence Diagram <br>
# Aqeel Ahmed
## Specification <br>
## Event Tables <br>
## Use Case Diagram <br>
## Use Case Description <br>
## Add <br>
## Delete <br>
## Edit <br>
## Find <br>
## Filter <br>
## Validates <br>
## Prototype Designs <br>
## Sequence Diagram <br>
# Mahammad Talha
## Specification <br>
## Event Tables <br>
## Use Case Diagram <br>
## Use Case Description <br>
vAdd <br>
## Delete <br>
## Edit <br>
## Find <br>
## Filter  <br>
## Validates Product <br>
## Prototype Designs <br>
## Sequence Diagram <br>

# Syed Naqvi - Stock Management - P2652259

## Specification

Managing the stock in warehouses is very vital for this system. Stock management includes the actual products that are available for sale and the details of them, similar to the products section. The products and stock systems would be closely related, as they are both needed to fulfill the core functionality. Customers would browse the products and then order them, which would mean that the stock would need to be checked, in order to fulfill the order. The main details in the stock, besides the main details of the product, would be the price and quantity of the product, to make sure that it could actually be ordered. These details can be altered accordingly by a staff member, who would be able to change these values to keep the system up-to-date. This system allows staff to keep track of the inventory and allows us to calculate and track expenses of the stock.

<!DOCTYPE html>
<html>

<body>

<h2>Event Tables</h2>
<table style="width:100%">
<tr>

<th> Subject</th>
<th> Verb</th>
<th> Object </th>
<th> Response </th>
</tr>

<tr>
<td>
Management
</td>
<td>
Add
</td>
<td>
Stock
</td>
<td>
System accepts the request and adds the products in the stock.
</td>
</tr>

<tr>
<td>
Management
</td>
<td>
Delete
</td>
<td>
Stock
</td>
<td>
System accepts the request and deletes the products in the stock.
</td>
</tr>


<tr>
<td>
Management
</td>
<td>
Edit
</td>
<td>
Stock
</td>
<td>
System accepts the request and modifies the product details in the stock.
</td>
</tr>



<tr>
<td>
Management
</td>
<td>
Find
</td>
<td>
Stock
</td>
<td>
System shows the requested search.
</td>
</tr>



<tr>
<td>
Management
</td>
<td>
Filter
</td>
<td>
Stock
</td>
<td>
System shows the requested search.
</td>
</tr>




<tr>
<td>
System
</td>
<td>
Validates
</td>
<td>
Stock
</td>
<td>
System looks for the validation of the data entered.
</td>
</tr>

</table>


<h2>Use Case Diagram<h2>

![Stock Management Use Case Diagram](https://user-images.githubusercontent.com/41834061/159083575-7944374d-91b6-4328-baf1-ae790723465f.jpg)

<h2>Use Case Description</h2>


### Add Product

| Description: | Case |
| --- | --- |
| Use Case Name (Short two- or three-word name)| Add/Product  |
| Use Case Description (Short description)| Management team adds data for a product into the stock system  |
| Use Case Author(s) (Who wrote this)| Syed  |
| Actor(s) (Who does this)| Management  |
| Locations (Where does this happen)| Online |
| Primary pathway | The management team adds item to stock to make it show on the system  |
| Alternate pathways (What other paths are there that are not the “happy path”?)| Management team tries to enter stock quantity that exceeds stock inventory storage capacity. It will result with error in quantity  |
| Exception pathways (What could possibly go wrong?)| Database connection show irresponsive behavior.|

### Delete Product

| Description: | Case |
| --- | --- |
| Use Case Name (Short two- or three-word name)| Delete/Product  |
| Use Case Description (Short description)| Management team deletes data of a product present in the stock system  |
| Use Case Author(s) (Who wrote this)| Syed  |
| Actor(s) (Who does this)| Management  |
| Locations (Where does this happen)| Online |
| Primary pathway | The management team deletes an item present in the stock.  |
| Alternate pathways (What other paths are there that are not the “happy path”?)| Management team tries to delete stock that is not present in the inventory. It will result with error in deletion request.  |
| Exception pathways (What could possibly go wrong?)| Database connection show irresponsive behavior.|

### Edit Product

| Description: | Case |
| --- | --- |
| Use Case Name (Short two- or three-word name)| Edit/Product  |
| Use Case Description (Short description)|Management team edit data of a product present in the stock system  |
| Use Case Author(s) (Who wrote this)| Syed  |
| Actor(s) (Who does this)| Management  |
| Locations (Where does this happen)| Online |
| Primary pathway | The management team deletes an item present in the stock.  |
| Alternate pathways (What other paths are there that are not the “happy path”?)| Management team tries to edit stock that is either not present or the edition request is invalid according to the system (Exceeding storage capacity or Product Details not entered properly). It will result with error in request.  |
| Exception pathways (What could possibly go wrong?)| Database connection show irresponsive behavior.|

### Find Product

| Description: | Case |
| --- | --- |
| Use Case Name (Short two- or three-word name)| Find/Product  |
| Use Case Description (Short description)|Management team finds data of a product present in the stock system  |
| Use Case Author(s) (Who wrote this)| Syed  |
| Actor(s) (Who does this)| Management  |
| Locations (Where does this happen)| Online |
| Primary pathway | The management team searches an item present in the stock.  |
| Alternate pathways (What other paths are there that are not the “happy path”?)| Management team tries to search for an item in the stock that is not present or the details given are invalid according to the system. It will result with error in request.  |
| Exception pathways (What could possibly go wrong?)| Database connection show irresponsive behavior.|

### Filter Product

| Description: | Case |
| --- | --- |
| Use Case Name (Short two- or three-word name)| Find/Product  |
| Use Case Description (Short description)|Management team filters data of a product present in the stock system  |
| Use Case Author(s) (Who wrote this)| Syed  |
| Actor(s) (Who does this)| Management  |
| Locations (Where does this happen)| Online |
| Primary pathway | The management team filters data present in the stock according to their need.  |
| Alternate pathways (What other paths are there that are not the “happy path”?)| Management team tries to filters an item in the stock that is not present or the details given are invalid according to the system. It will result with error in request.  |
| Exception pathways (What could possibly go wrong?)| Database connection show irresponsive behavior.|

### Validates Product

| Description: | Case |
| --- | --- |
| Use Case Name (Short two- or three-word name)| Validates/Product  |
| Use Case Description (Short description)|System validates data entered by management team  |
| Use Case Author(s) (Who wrote this)| Syed  |
| Actor(s) (Who does this)| System |
| Locations (Where does this happen)| Online |
| Primary pathway | System validates the requests sent by the management team  |
| Alternate pathways (What other paths are there that are not the “happy path”?)| System denies the requests of the management team due to errors in their requests.  |
| Exception pathways (What could possibly go wrong?)| Database connection show irresponsive behavior.|

<h2>Prototype Designs</h2><br>

![image](https://user-images.githubusercontent.com/41834061/159085344-13a63869-509e-4cad-9fa7-caad2db5659a.png)
<br>
![image](https://user-images.githubusercontent.com/41834061/159085372-66362d99-c57b-4fcb-a188-6b511c052ac4.png)<br>
![image](https://user-images.githubusercontent.com/41834061/159085412-3ca22401-e134-44ce-84fc-eea4ae30df3b.png)<br>
![image](https://user-images.githubusercontent.com/41834061/159085444-4b4e5467-f526-4109-bd51-2ff9ef4f26a5.png)<br>
![image](https://user-images.githubusercontent.com/41834061/159085468-a15bfea0-1e91-46d6-a558-2203dcee071c.png)<br>

<h2>Sequence Diagram</h2><br>

![image](https://user-images.githubusercontent.com/41834061/159085624-dbe6bfa2-594e-441b-b253-038ccf445f39.png)

</body>
</html>










