## Overview

The **Consigned Inventory** resources in the POS Portal API are essential for managing inventory that is stored at a POS Portal warehouse location but remains owned by the by the client until it is used or sold. This guide will walk you through how to use these resources to effectively track and manage consigned inventory within our system.

## Managing Consigned Inventory

Consigned inventory management involves tracking the stock levels at  each POS Portal warehouse location, ensuring that the inventory is accurately recorded, and managing its use over time. Below are the key steps for using the consigned inventory resources in the POS Portal API.

### Step 1: Retrieve Consigned Inventory

The first step in managing consigned inventory is to retrieve detailed information about the inventory that is currently consigned to a specific location.

- **Get Consigned Inventory**  
  Use this endpoint to retrieve a list of all consigned inventory items associated with a specific merchant or location. This allows you monitor inventory levels and track which items are still owned by you, but have not shipped out from a POS Portal facility. The response will include details such as product IDs, quantities, and status of each consigned item, helping you maintain accurate records of the inventory at customer locations.

  ```http
  GET /v2/inventory/consigned

**Sample Request**  
```JSON
  {
    "merchantId": "12345",
    "locationId": "67890"
  }
```
### Step 2: Track Inventory Usage

Once the consigned inventory has been retrieved, you can track its usage over time. This includes monitoring when items are used, sold, or need replenishment.

- **Track Consigned Inventory Usage**  
  Use this endpoint to update the status of consigned inventory as it is used or sold. This helps in keeping your inventory records up to date and ensures that stock levels are accurate. The request below will update the inventory levels accordingly, ensuring that both the supplier and customer have accurate and up-to-date information.

  ```http
  POST /v2/inventory/consigned/usage

**Sample Request**  
```JSON
{
  "merchantId": "12345",
  "productId": "67890",
  "quantityUsed": 10,
  "dateUsed": "2024-08-12"
}
```
### Step 3: Replenish Consigned Inventory

To ensure that consigned inventory levels are sufficient to meet customer demand, it’s important to monitor stock levels and replenish inventory when necessary.

- **Replenish Consigned Inventory**  
  Use this endpoint to reorder or replenish consigned inventory when levels fall below a certain threshold. This ensures that customers always have enough stock on hand to meet their needs. By automating the replenishment process, you can maintain optimal inventory levels and prevent stockouts at customer locations.

  ```http
  POST /v2/inventory/consigned/replenish

**Sample Request**  
```JSON
{
  "merchantId": "12345",
  "productId": "67890",
  "quantityReplenished": 50,
  "dateReplenished": "2024-08-12"
}
```
## Summary

Effective management of consigned inventory is crucial for maintaining accurate stock levels and ensuring customer satisfaction. By using the consigned inventory resources in the POS Portal API, you can track inventory usage, update records in real-time, and automate replenishment processes to keep your operations running smoothly.

For more detailed information on each endpoint and its parameters, please refer to the [POS Portal API Documentation](https://api.posportal.com/swagger-ui/index.html#/Inventory).
