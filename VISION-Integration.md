## **VISION Integration**
The VISION integration feature is used instead of VISION import. The VISION integration allows for the capability to pull down **Consignee, Programme, Sales Order, Purchase Order and Release Order** data automatically through the particular endpoints provided by Unicef WebService, then save those data into Eums database.

## **How to work**
The VISION integration function needs a **start date** to work at the first time. Once a start date is set on the following page, the sync will be triggered immediately. It may takes a long time, depends on the start date just set. Note that currently the start date can only be changed to an earlier date. e.g. The start date is set initially to 10-Dec-2015, the start date can be changed to 1-Dec-2015, but can not be changed to 20-Dec-2015. After the first time sync, the sync task will be run at midnight daily.

## **Sales Orders**
Below are the required fields:

_- SALES_ORDER_NO_
_- MATERIAL_CODE_
_- SO_ITEM_DESC_
_- NET_VALUE_
_- WBS_REFERENCE_
_- SO_ITEM_NO_
_- CREATE_DATE_
_- UPDATE_DATE_

NOTE: All other sales order fields pulled down from the WebService will be ignored.
The WBS code got from the WebService is usually like 4140A004118007001, EUMS removes the last 6 digits and add slash before importing to the system.
So the WBS code is like 4140/A0/04/118 in EUMS.

Current functionality for the sales order import goes as follows for each sales order object:

- Look to see if a sales order exists in system matching the SALES_ORDER_NO. If no sales order exists a new one is created, else the matching value is used to import the sales order item.
- Find if a sales order item already exits in system matching the SO_ITEM_NO as well as the MATERIAL_CODE and SO_ITEM_DESC If no sales order item exists in the system a new one is created else it is ignored.

## **Purchase Orders**
Below are the required fields:

_- PO_NUMBER_
_- PO_ITEM_
_- PO_TYPE_
_- MATERIAL_CODE_
_- MATERIAL_DESC_
_- AMOUNT_USD_
_- PO_ITEM_QTY_
_- SO_NUMBER_
_- PREQ_ITEM_
_- CREATE_DATE_
_- UPDATE_DATE_

NOTE: All other purchase order fields pulled down from the WebService will be ignored.
Only purchase order types _NB, ZLC, ZUB, ZOC_ are supported in EUMS, any other purchase order types will be ignored.

The purchase order import requires sales orders to exist in the system in order to tie purchase orders to a relevant sales order.These must exist in order for purchase orders to be imported.

NOTE: The creating of the purchase order item no longer tie the existing of the sales order item.

Current functionality for the purchase order import goes as follows for each purchase order object:

- Look to see if a purchase order exists in the system matching the PO_NUMBER If a matching value is found it is used to import the purchase order item. If no matching purchase order is found, the import first looks to see if a matching SO_NUMBER exists in the system. If no sales order exists, this purchase order is ignored and the import moves onto the next one, else if found a new purchase order is created.
- If a purchase order is imported in step 1, all purchase order items related to this purchase order will be imported into system unless it has some invalid field value, such as zero amount.

## **Release Orders**
Below are the required fields:

_- RELEASE_ORDER_NUMBER_
_- RELEASE_ORDER_ITEM_
_- SHIPMENT_END_DATE_
_- MATERIAL_NUMBER_
_- DELIVERY_QUANTITY_
_- VALUE_
_- CONSIGNEE_
_- SO_NUMBER_
_- PO_NUMBER_
_- WAYBILL_NUMBER_
_- PO_ITEM_

NOTE: All other release order fields pulled down from the WebService will be ignored.
Any release order item that has nill for quantity, value, waybill, consignee details or shipment end date will NOT be imported.

The release order import requires sales orders and purchase orders to exist in the system in order to tie release orders to a relevant purchase order and the corresponding purchase order items. These must exist in order for release orders to be imported.

Current functionality for the release order import goes as follows for each release order object:

- Look to see if a release order exists in the system matching the RELEASE_ORDER_NUMBER If a matching value is found it is used to import the release order item. If no matching release order is found, the import first looks to see if a matching SO_NUMBER and matching PO_NUMBER exist in the system. If any of these are not found, this release order is ignored and the import moves onto the next one, else if both are found a new release order is created.
- Find if a purchase order item already exits in system matching the PO_NUMBER and the PO_ITEM. If no purchase order item exists in the system that release order is ignored.
- However, if a purchase order item is found then look to see if a release order item already exits in the system matching the RELEASE_ORDER_ITEM and having the same purchase order item found in step 2. If no release order item exists in the system a new one is created, else it is ignored.

## **Consignees**
Below are the required fields:

_- CONSIGNEE_NAME_
_- CONSIGNEE_CODE_

NOTE: All other consignee fields pulled down from the WebService will be ignored.
Only the CONSIGNEE_CODE will be treated as the identification as consignees with the same name may have multiple CONSIGNEE_NAME.

Current functionality for the consignee import goes as follows for each consignee object:

- Look to see if a consignee exists in the system matching the CONSIGNEE_CODE, if a matching one is found, the consignee name will be updated as per the CONSIGNEE_NAME, else a consignee will be created.

## **Programmes**

_- OUTCOME_DESCRIPTION_
_- OUTCOME_WBS_

NOTE: All other programme fields pulled down from the WebService will be ignored.

Current functionality for the programme import goes as follows for each programme object:

- Look to see if a programme exists in the system matching the OUTCOME_WBS, if a matching one is found, the programme description will be updated as per the OUTCOME_DESCRIPTION, else a programme will be created.