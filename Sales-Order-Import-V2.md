The sales order import file allows customers to place orders using a file.

## Field Definitions
* The file is a standard CSV, with headers required 
* All fields must be present in the CSV, but fields not marked as required may be left blank

| Field # | Required | Field Name | Description
| --- | --- | --- | --- |
| 1 | Y | PONumber | PO Number
| 2 | Y | Name | Shipping Address: Name
| 3 | Y | Address1 | Shipping Address: Address Line 1
| 4 | Y | Address2 | Shipping Address: Address Line 2
| 5 | Y | State | Shipping Address: State (2 character)
| 6 | Y | Zip | Shipping Address: Zip
| 7 | N | Country | Shipping Address: Country (2 character ISO code). Defaults to "US" if left blank
| 8 | N | RDI | Shipping Address: Residential Delivery Indicator, either "Residential" or "Commercial". Defaults to "Residential" if left blank
| 9 | N | Phone | Shipping Address: Phone Number
| 10 | N | Email | Shipping Address: Email Address
| 11 | Y | ShippingMethod | Shipping Method
| 12 | N | Comments | Order-level notes/comments
| 13 | Y | SKU | Product SKU
| 14 | Y | Quantity| Quantity

## Notes
* Use one line for each line item in each order. Lines #1-12 are duplicated for each line item
* Multiple orders may be present in one file. Orders are grouped by distinct PO Number
* The customer and billing information is inferred by the FTP account used to upload the file
* Product SKU is validated and price (including applicable discounts) is calculated during import 

## Sample

```
PONumber,Name,Address1,Address2,City,State,Zip,Country,RDI,Phone,Email,ShippingMethod,Comments,SKU,Quantity
TEST-187,Bernice L. Espino,137 Viking Drive,Unit 260,Westerville,OH,43081,,,740-792-4439,BerniceLEspino@jourrapide.com,3rd Party-FedEx Gr,Special Instructions,TEST-W,1
TEST-187,Bernice L. Espino,137 Viking Drive,Unit 260,Westerville,OH,43081,,,740-792-4439,BerniceLEspino@jourrapide.com,3rd Party-FedEx Gr,Special Instructions,TEST-D-M,2
TEST-187,Bernice L. Espino,137 Viking Drive,Unit 260,Westerville,OH,43081,,,740-792-4439,BerniceLEspino@jourrapide.com,3rd Party-FedEx Gr,Special Instructions,TEST-R,1
TEST-187,Bernice L. Espino,137 Viking Drive,Unit 260,Westerville,OH,43081,,,740-792-4439,BerniceLEspino@jourrapide.com,3rd Party-FedEx Gr,Special Instructions,TEST-O-M,3
TEST-187,Bernice L. Espino,137 Viking Drive,Unit 260,Westerville,OH,43081,,,740-792-4439,BerniceLEspino@jourrapide.com,3rd Party-FedEx Gr,Special Instructions,TEST-F-S,1
```
