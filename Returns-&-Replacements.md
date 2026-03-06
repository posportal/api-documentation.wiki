## Overview

The **Returns** functionality in the POS Portal API is essential for handling product returns efficiently. This guide will walk you through the process of using the returns-related resources, including **Returns**, **Return Reasons**, and **Return Items**, to effectively manage and process returns within your system.

**NOTE:** Returns are not required to be managed via the API and are independent of the ordering process. In fact, Portal Access is often the preferred method for most clients when submitting returns.


For a quick review of what the workflow should look like to submit a return, please review the image below (click on the image to enlarge it):
[![Workflow](https://github.com/user-attachments/assets/385ac518-678e-491e-8aed-2561e8c06bba)](https://github.com/user-attachments/assets/385ac518-678e-491e-8aed-2561e8c06bba)


## Managing Returns and Replacements

Returns management involves several key activities, including creating returns, understanding the reasons behind returns, and managing the items involved in a return. Below is a step-by-step guide on how to use the returns-related resources in the POS Portal API.

### Step 1: Create and Manage Returns or Replacements

Creating and managing returns is the first step in the returns management process. This involves initiating a return for a specific order or item and tracking its progress.

- **Create a Return**  
  To initiate a return for an order or specific item, use the following endpoint. This allows you to create a return record within the system, providing the necessary details to process the return. The {entity} parameter represents the type of entity you are returning (e.g., order), and {id} is the identifier for that entity.

  ```http
  POST /v2/returns/{entity}/{id}
  

- **Get Return Details**  
  After creating a return, you can retrieve detailed information about it using this endpoint. This includes the status of the return, the items involved, and any other relevant details. The following endpoint is essential for tracking the progress of a return and ensuring that it is processed correctly.

  ```http
  GET /v2/returns/{id}

### Step 2: Understand Return Reasons

Understanding why products are returned is critical for improving your products and customer satisfaction. The POS Portal API allows you to retrieve standardized return reasons.

- **Get Return Reasons**  
  Use this endpoint to access a list of predefined return reasons. This information helps in categorizing and analyzing returns to identify trends and areas for improvement. The {type} parameter below allows you to specify the type of return reason you want to retrieve, such as for specific products or services.

  ```http
  GET /v2/returns/reasons/{type}

### Step 3: Manage Return Items

Managing the specific items involved in a return is crucial for ensuring that all returned products are accounted for and processed appropriately.

- **Get Return Items**  
  Retrieve detailed information about the items involved in a return using this endpoint. This includes information such as the product ID, quantity, and condition of the returned items. This endpoint helps you keep track of each item being returned, ensuring that your inventory records are accurate and up-to-date. If this request returns no items, please check with your POS Portal account manager as some account configuration is required for this request to return applicable data.

  ```http
  GET /v2/returns/{entity}/{id}/items


For more detailed information on the Returns endpoint and its parameters, please refer to the [POS Portal API Documentation](https://api.posportal.com/swagger-ui/index.html#/Return).