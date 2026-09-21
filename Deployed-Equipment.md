## Overview

The **Deployed Equipment** resources in the POS Portal API are used to manage devices or equipment that are associated with specific merchants. These resources allow you to retrieve deployed devices, view equipment details, install equipment when necessary, and maintain equipment records throughout their lifecycle.

When POS Portal ships a device to a merchant, a Deployed Equipment record is systematically created for that device at the time of shipment. A Deployed Equipment record may also have been previously created by the client through the API.

Because of this, clients should first determine whether the device already exists as Deployed Equipment before attempting to install it.

> **Important:** A new Deployed Equipment record should only be created when the device does not already exist under the merchant.

Deployed Equipment is also an important part of the [**Returns & Replacements**](https://github.com/posportal/api-documentation/wiki/Returns-&-Replacements) workflow. When returning or replacing a serialized device, the applicable Deployed Equipment record is used to identify the physical device being returned or replaced.

## Managing Deployed Equipment

The general process for managing a device is:

1. Retrieve the Deployed Equipment associated with the merchant.
2. Determine whether the device already exists as Deployed Equipment.
3. If the device exists, use the existing Deployed Equipment record.
4. If the device does not exist, install it using the Deployed Equipment API.
5. Once the appropriate Deployed Equipment record has been identified or created, it can be used in applicable downstream processes such as a return or replacement.

### Step 1: Retrieve Deployed Equipment

Before installing a device, first determine whether it already exists as Deployed Equipment under the merchant.

A device may already have a Deployed Equipment record because:

- POS Portal previously shipped the device to the merchant and systematically created the Deployed Equipment record at the time of shipment.
- The client previously installed the device using the Deployed Equipment API.

Use the Deployed Equipment resource to retrieve equipment associated with the merchant:

```http
GET /v2/deployedequipment
```

**Sample Request**

```json
{
  "merchantId": "12345"
}
```

The response can be used to identify the appropriate device and its `deployedEquipmentId`.

If the device already exists, **do not create another Deployed Equipment record**. Use the existing `deployedEquipmentId` for the applicable downstream process.

For example, if the device is being returned or replaced, the existing `deployedEquipmentId` can be used as part of the [**Returns & Replacements**](https://github.com/posportal/api-documentation/wiki/Returns-&-Replacements) workflow.

If the device cannot be found, proceed to **Step 3: Install Deployed Equipment**.

### Step 2: Retrieve Specific Equipment Details

Once a Deployed Equipment record has been identified, you may need additional information about that specific device.

Use the following endpoint to retrieve detailed information about a specific Deployed Equipment record:

```http
GET /v2/deployedequipment/{id}
```

The `{id}` represents the `deployedEquipmentId` of the device.

The response can provide additional information about the deployed device, including its product and configuration information.

### Step 3: Install Deployed Equipment When No Existing Record Is Found

A client only needs to install a device when an appropriate Deployed Equipment record **does not already exist** under the merchant.

This may occur when a client needs to manage, return, or replace a device that was **not originally shipped or deployed by POS Portal** and has not previously been installed through the API.

In this situation, use the following endpoint to create the Deployed Equipment record:

[**POST /v2/deployedequipment**](https://api.posportal.com/swagger-ui/index.html#/Deployed%20Equipment/createDeployedEquipment)

#### Required Fields

For this use case, only the following fields are required:

| Field | Description |
| --- | --- |
| `merchantId` | The POS Portal Merchant ID where the device is installed. |
| `installedProduct.id` | The **No Condition Product ID** associated with the device. |
| `serialNumber` | The serial number of the device. If the actual serial number is unknown, a dummy serial number may be provided. |

#### Finding the No Condition Product ID

The `installedProduct.id` must be the **No Condition Product ID** associated with the device, rather than the New or Refurbished Product ID.

The No Condition Product represents the device at the Deployed Equipment level and is shared by the corresponding New and Refurbished products.

To identify the correct No Condition Product ID, use:

[**GET /v2/products/{id}**](https://api.posportal.com/swagger-ui/index.html#/Product/getProductById)

The client can use either the **New Product ID** or the **Refurbished Product ID** when making this request. Both products will reference the same `noConditionProduct`.

The response will include:

```json
"noConditionProduct": {
  "id": 123456,
  "name": "Example Device"
}
```

Use the value returned in `noConditionProduct.id` as the `installedProduct.id` when creating the Deployed Equipment record.

#### Minimum Request Example

Once the Merchant ID and No Condition Product ID have been identified, the equipment can be installed using a request similar to the following:

```json
{
  "merchantId": 12345,
  "installedProduct": {
    "id": 123456
  },
  "serialNumber": "ABC123456"
}
```

If the actual serial number is not known, a dummy serial number may be provided:

```json
{
  "merchantId": 12345,
  "installedProduct": {
    "id": 123456
  },
  "serialNumber": "UNKNOWN-12345"
}
```

Additional equipment and configuration information can also be provided when applicable. Refer to the [**POST /v2/deployedequipment**](https://api.posportal.com/swagger-ui/index.html#/Deployed%20Equipment/createDeployedEquipment) OpenAPI documentation for the complete request schema.

### Step 4: Use the Deployed Equipment Record

Once the appropriate Deployed Equipment record has been identified—or created when one did not previously exist—the `deployedEquipmentId` can be used in applicable downstream API processes.

For example, when a serialized device needs to be returned or replaced, the `deployedEquipmentId` identifies the specific device involved in the request.

At a high level, the process is:

1. **Retrieve Deployed Equipment:** Check whether the device already exists under the merchant.
2. **Device Found:** Use the existing `deployedEquipmentId`.
3. **Device Not Found:** Identify the appropriate No Condition Product ID and create the Deployed Equipment record using [**POST /v2/deployedequipment**](https://api.posportal.com/swagger-ui/index.html#/Deployed%20Equipment/createDeployedEquipment).
4. **Continue the Applicable Workflow:** Use the existing or newly created `deployedEquipmentId` for the applicable process.

For instructions on identifying returnable equipment and submitting a return or replacement, refer to the [**Returns & Replacements**](https://github.com/posportal/api-documentation/wiki/Returns-&-Replacements) documentation.

### Step 5: Update Deployed Equipment

As equipment is used, its information may need to be updated. Keeping Deployed Equipment records current helps maintain accurate device information throughout the equipment lifecycle.

- **Update Deployed Equipment**  
  Use this endpoint to update details associated with an existing Deployed Equipment record.

  ```http
  POST /v2/deployedequipment/{id}
  ```

## Summary

Before creating a Deployed Equipment record, clients should always determine whether the device already exists under the merchant.

If POS Portal originally shipped the device, the Deployed Equipment record is systematically created at the time of shipment. A record may also already exist if the client previously installed the equipment through the API.

Therefore:

- **If the device already exists:** Use the existing `deployedEquipmentId`.
- **If the device does not exist:** Create the Deployed Equipment record using [**POST /v2/deployedequipment**](https://api.posportal.com/swagger-ui/index.html#/Deployed%20Equipment/createDeployedEquipment).
- **If the device is being returned or replaced:** Use the applicable `deployedEquipmentId` and continue with the [**Returns & Replacements**](https://github.com/posportal/api-documentation/wiki/Returns-&-Replacements) workflow.

When a device needs to be installed, the appropriate No Condition Product ID can be identified using [**GET /v2/products/{id}**](https://api.posportal.com/swagger-ui/index.html#/Product/getProductById).

For more detailed information on the Deployed Equipment endpoints and their parameters, please refer to the [POS Portal API Documentation](https://api.posportal.com/swagger-ui/index.html#/Deployed%20Equipment).