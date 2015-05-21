# Guide To VISION Import

The VISION import feature in EUMS allows for the capability to import **Sales Order**, **Purchase Order** and **Release Order** data exported from VISION. The data for each one of these needs to be exported according to the formats given below.

**NOTE:** All files must have the headers in the first row and data in all following rows otherwise the import will break.

***

### Sales Orders

_Below are the required fields:_

*   Column 1 / Column A: Sales Document
*   Column 2 / Column B: Sales Document Item
*   Column 3 / Column C: Material
*   Column 4 / Column D: Sales Order Qty
*   Column 6 / Column F: Item budget
*   Column 10 / Column J: Document Date
*   Column 11 / Column K: Description
*   Column 14 / Column N: WBS Element

**Note:** _All other column data in the sales order file will be ignored._

Current functionality for the sales order import goes as follows for each row in the file:

1. Look to see if a sales order exists in the system matching the Sales Document number (Column 1). If no sales order exists a new one is created, else the matching value is used to import the sales order item.
2. Find if a sales order item already exits in the system matching the Sales Document number (Column 1) as well as the Material code (Column 3) and Description (Column 11). If no sales order item exists in the system a new one is created else it is ignored.

***

### Purchase Orders

_Below are the required fields:_

*   Column 7: PurchDoc
*   Column 8: PO Item
*   Column 10: Material
*   Column 11: PurchaseOrderMaterialText
*   Column 17: USD Value
*   Column 19: QntyPoLineOrder
*   Column 21: Sales Document
*   Column 22: Soitem
*   Column 43: PO Release Date

**Note:** _All other column data in the purchase order file will be ignored._

The purchase order import requires sales orders to exist in the system in order to tie purchase orders to a relevant sales order and the corresponding sales order item. These must exist in order for purchase orders to be imported.

Current functionality for the purchase order import goes as follows for each row in the file:

1. Look to see if a purchase order exists in the system matching the PurchDoc number (Column 7). If a matching value is found it is used to import the purchase order item. If no matching purchase order is found, the import first looks to see if a matching Sales Order (Column 21) exists in the system. If no sales order exists, that row is ignored and the import moves onto the next row, else if found a new purchase order is created.
2. Find if a sales order item already exits in the database matching the Soitem (Column 22) for the sales order found in step 1. If no sales order item exists in the system that row is ignored.
3. However, if a sales order item is found then look to see if a purchase order item already exits in the database matching the PurchDoc (Column 6) and the PO Item (Column 8) as well as having the same sales order item found in step 2. If no purchase order item exists in the system a new one is created, else it is ignored.

***

### Release Orders

_Below are the required fields:_

*   Column 1 / A: Release Order Number
*   Column 2 / B: Release Order Item
*   Column 4 / D: Recommended Delivery Date
*   Column 5 / E: Material
*   Column 6 / F: Material Description
*   Column 7 / G: Delivery Quantity
*   Column 8 / H: Value
*   Column 12 / L: Consignee
*   Column 13 / M: Consignee Name
*   Column 15 / O: Sales Document
*   Column 16 / P: Purchasing Document
*   Column 23 / W: Waybill Number
*   Column 41 / AO: Sales Document Item
*   Column 42 / AP : Purchasing Item 

**Note:** _All other column data in the release order file will be ignored._

The release order import requires sales orders and purchase orders to exist in the system in order to tie release orders to a relevant purchase order and the corresponding purchase order items. These must exist in order for release orders to be imported. 

Current functionality for the release order import goes as follows for each row in the file:

1. Look to see if a release order exists in the system matching the Release Order Number (Column 1). If a matching value is found it is used to import the release order item. If no matching release order is found, the import first looks to see if a matching Sales Document (Column 15) and matching Purchasing Document (Column 15) exist in the system. If any of these are not found, that row is ignored and the import moves onto the next row, else if both are found a new release order is created.
2. Find if a purchase order item already exits in the database matching the Purchasing Document (Column 16) and the Purchasing Item (Column 42). If no purchase order item exists in the system that row is ignored.
3. However, if a purchase order item is found then look to see if a release order item already exits in the system matching the Release Order Item (Column 2) and having the same purchase order item found in step 2. If no release order item exists in the system a new one is created, else it is ignored.
 
***

# Consignees and Programmes

This data can be pulled from VISION and is needed for the initial setup of a country. In order to import this data into EUMS follow the format and guide defined in the [Deployment Guide](https://github.com/unicefuganda/eums/wiki/Deployment-Guide).