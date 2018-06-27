---
layout: page
title: Implementing the Data Adapter Interface
---

Data Adapter is used for connecting Web Flow to client backend systems. It allows to interact with backends for user authentication, SMS authorization, read additional data required for the operation as well as notify client backend about operation changes.   

## DataAdapter Interface

The interface methods are defined in the [DataAdapter interface](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java):

- [authenticateUser](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java#L43) - perform user authentication with remote backend based on provided credentials
- [fetchUserDetail](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java#L52) - retrieve user details for given user ID
- [fetchBankAccounts](https://github.com/lime-company/powerauth-webflow-customization/blob/3e2a7c1a2ad926e3dfeffff7b5df449e50480b4e/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/lib/dataadapter/api/DataAdapter.java#L65) - retrieve bank account information for given user
- [decorateFormData](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java#L62) - retrieve form data and decorate it
- [formDataChangedNotification](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java#L71) - method is called when operation form data changes to allow notification of client backends
- [operationChangedNotification](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java#L80) - method is called when operation status changes to allow notification of client backends
- [generateAuthorizationCode](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java#L89) - generate authorization code for authorization SMS message
- [generateSMSText](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java#L100) - generate SMS text for authorization SMS message
- [sendAuthorizationSMS](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/app/dataadapter/api/DataAdapter.java#L110) - send authorization SMS message

## Customizing Data Adapter

Following steps are required for customization of Data Adapter.

1. Consider which methods need to be implemented in your project:
  - [authenticateUser](https://github.com/lime-company/powerauth-webflow-customization/blob/3e2a7c1a2ad926e3dfeffff7b5df449e50480b4e/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/lib/dataadapter/api/DataAdapter.java#L44) (optional) - implementation is required in case any Web Flow operation needs to authenticate the user using a username/password login form
  - [fetchUserDetail](https://github.com/lime-company/powerauth-webflow-customization/blob/3e2a7c1a2ad926e3dfeffff7b5df449e50480b4e/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/lib/dataadapter/api/DataAdapter.java#L53) (required) - provides information about the user (user ID and name) for the OAuth 2.0 protocol
  - [fetchBankAccounts](https://github.com/lime-company/powerauth-webflow-customization/blob/3e2a7c1a2ad926e3dfeffff7b5df449e50480b4e/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/lib/dataadapter/api/DataAdapter.java#L65) (optional) - implementation is required in case any Web Flow operation requires the user to choose a bank account during the operation
  - [formDataChangedNotification](https://github.com/lime-company/powerauth-webflow-customization/blob/3e2a7c1a2ad926e3dfeffff7b5df449e50480b4e/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/lib/dataadapter/api/DataAdapter.java#L74) (optional) - implementation is required in case the client backends need to be notified about user input during an operation
  - [operationChangedNotification](https://github.com/lime-company/powerauth-webflow-customization/blob/3e2a7c1a2ad926e3dfeffff7b5df449e50480b4e/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/lib/dataadapter/api/DataAdapter.java#L83) (optional) - implementation is required in case the client backends need to be notified about operation status changes
  - [sendAuthorizationSMS](https://github.com/lime-company/powerauth-webflow-customization/blob/3e2a7c1a2ad926e3dfeffff7b5df449e50480b4e/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/lib/dataadapter/api/DataAdapter.java#L92) (optional) - implementation is required in case any Web Flow operation needs to authorize the user using SMS authorization

2. Implement the DataAdapter interface:
  - Clone project [powerauth-webflow-customization](https://github.com/lime-company/powerauth-webflow-customization) from GitHub.
  - Update the pom.xml to add any required additional dependencies.
  - Create proprietary client (+ client config) for your web services.
  - Implement the Data Adapter interface by providing your own implementation in the [DataAdapterService class](https://github.com/lime-company/powerauth-webflow-customization/blob/develop/powerauth-data-adapter/src/main/java/io/getlime/security/powerauth/lib/dataadapter/impl/service/DataAdapterService.java). You can override the sample implementation.
