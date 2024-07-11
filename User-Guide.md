This user guide contains a description of the different tasks that can be performed in the Business API Ecosystem using its web interface. This section is organized so the actions related to a particular user role are grouped together.

# Using Organizations
The Business API Ecosystem supports organizations as defined by the FIWARE IdM. These organizations can use the system as if they were users, being possible to create organizations catalogs and offerings or acquire them.

If the user belongs to an organization this platform makes them log as that organization. If needed, the platform allows changing the session so the user can be logged as other organizations that them belong or as the user themself. To do that, it is used the Change Session option of the user menu.

![001-Change-Session](https://github.com/laraminones/BAE-Frontend/assets/49403564/61a18a9a-2d7f-4fbc-827b-918565158bdd)

# Profile Configuration

## General

All the users of the system can configure their profile, so they can configure their personal information as well as their billing addresses and contact mediums.

To configure the user profile, the first step is opening the Profile section located in the user menu.

![002-Select-Profile](https://github.com/laraminones/BAE-Frontend/assets/49403564/8748e189-cf8b-41b3-9955-a2a82d1088a9)

In the displayed view, it can be seen that some information related to the account is already included (Username, Email, Access token). This information is the one provided by the IdM after the login process.

The profile to be updated depends on whether the user is acting on behalf an organization or himself. In both cases, to update the profile, fill in the required information and click on Update.

For users, personal information is provided.
![003-User-Profile](https://github.com/laraminones/BAE-Frontend/assets/49403564/a910a1f7-62a7-46ba-8ebb-53bc4d3bf48d)
_Note: Only the Name and Lastname fields are mandatory._

For organizations, general organization info is provided.
![004-Org-Profile](https://github.com/laraminones/BAE-Frontend/assets/49403564/69af4e5b-548f-48a9-83c8-f705e3564f0a)
In this case, Organizations are allowed to change its name and add/update contact mediums.
In order to do that, you should select the medium type (i.e. Email, Postal Address or Phone Number), fill the required fields and click on Save. Once you've created as many contact mediums as you need you should click on Update.

In the following images an example of each contact medium creation form is shown.

![005-Org-Contact-Email](https://github.com/laraminones/BAE-Frontend/assets/49403564/468917c7-e4ae-4a37-8ed6-453f16ee0184)
![006-Org-Contact-Address](https://github.com/laraminones/BAE-Frontend/assets/49403564/26fd2188-cb2c-423f-8d9d-4f61dab1ca83)
![007-Org-Contact-Phone](https://github.com/laraminones/BAE-Frontend/assets/49403564/950002b2-0871-44ce-9674-3eef5e7dcd22)

Furthermore, if you need to update any of the created contact mediums you should click the _Edit_ button (example shown in the following image) of the specific contact medium and change the wanted fields. The same goes if you need to delete a contact medium, in this case you should click the _Delete_ button.

![008-Org-Update-Contact](https://github.com/laraminones/BAE-Frontend/assets/49403564/169a96fd-aab4-4b1d-ae0b-7f8c009a9016)

## Billing addresses

In the Billing addresses section both Users and Organizations have the same view where the are able to create/update Billing Addresses.

To create a billing address, fill in the fields and click on Add billing address.

![009-Create-Billing-Address](https://github.com/laraminones/BAE-Frontend/assets/49403564/2d26b0b8-5aa0-463f-ad63-61bee9aaacba)

To update a billing address, click the _Edit_ button of the specific address, change the wanted fields and click on _Update billing address_.
![010-CreatedBilling](https://github.com/laraminones/BAE-Frontend/assets/49403564/bbff243b-7e8f-4deb-a988-dfd21d31ab8e)
![011-Update-Billing-Address](https://github.com/laraminones/BAE-Frontend/assets/49403564/4aaadf25-74e1-4cb1-947f-c44aabfc18a6)

# Admin

If the user of the Business API Ecosystem is an admin, he will be able to access the Administration section of the web portal. This section is located in the user menu.
![012-Adinitration-Section](https://github.com/laraminones/BAE-Frontend/assets/49403564/ffa60bd3-c61c-4422-8f8c-29bcd65bfce9)

## Manage categories

Admin users are authorized to create the system categories that can be used by Sellers to categorize their catalogs, products, and offerings.

To create categories, go to the Administration section, and click on _Add New category_.

![013-Admin-Categories](https://github.com/laraminones/BAE-Frontend/assets/49403564/3fc495ca-b001-42fb-b1f8-0f26921342a0)

Then, provide a name and an optional description for the category. Once the information has been included, click on _Next_, and then on _Create category_.

![014-Create-Category](https://github.com/laraminones/BAE-Frontend/assets/49403564/5a3efcb0-0566-412e-83f4-c4ff9c70c0e3)
![015-Finish-Create-Category](https://github.com/laraminones/BAE-Frontend/assets/49403564/f2576fdb-7c90-4844-9f7a-e30c3449144c)

Categories in the Business API Ecosystem can be nested, so you can choose a parent category if you want while creating.

![016-Create-Nested-Category](https://github.com/laraminones/BAE-Frontend/assets/49403564/768069f5-e8b5-4f6c-a1e3-d2374dd2779d)

Existing categories can be updated. To edit a category click on the _Edit_ button of the specific category.
![017-Select-Update-Category](https://github.com/laraminones/BAE-Frontend/assets/49403564/8228b827-6f7e-4f01-b285-7868a95c4190)

Then edit the corresponding fields, click on _Next_ and then on _Update category_.
![018-Update-Category](https://github.com/laraminones/BAE-Frontend/assets/49403564/7e51ec8f-ad37-4888-b923-dfd568245761)
![019-Finish-Update-Category](https://github.com/laraminones/BAE-Frontend/assets/49403564/267df901-96bf-4b9a-8e28-b6ce28271516)

Additionally, it is possible to filter the shown categories by its state. To do that, click on _Filter by state_ and choose the required parameters.

![023-Filter-Categories-By-State](https://github.com/laraminones/BAE-Frontend/assets/49403564/9b6a1c2c-28f6-4641-a4d8-acdf414feb08)


# Seller

If the user of the Business API Ecosystem has the Seller role, they will be able to monetize their products by creating, catalogs, product specifications and product offerings. All these objects are managed accessing _My Offerings_ section located in the user menu.

![020-Select-MyOfferings](https://github.com/laraminones/BAE-Frontend/assets/49403564/b6b37a7b-5062-413c-9559-9a5d2186fa1f)

## Manage catalogues

The Catalogues section is the one that is open by default when the seller accesses _My Offerings_ section. This section contains the catalogues the seller has created.

![021-Catalogs-Section](https://github.com/laraminones/BAE-Frontend/assets/49403564/363a3519-c3b7-4c98-8e30-4b71b1c69295)

Additionally, it is possible to filter the shown catalogues by its state. To do that, click on _Filter by state_ and choose the required parameters.

![022-Filter-Catalog-By-State](https://github.com/laraminones/BAE-Frontend/assets/49403564/75c0eb8e-6c24-4d1e-be42-b99e44e63409)

To create a new catalogue click on the _Add new catalogue_ button.

![024-Select-Create-Catalog](https://github.com/laraminones/BAE-Frontend/assets/49403564/8c4d22a1-bdea-44d0-b699-dcb3fb950b9c)

Then, provide a name and an optional description for the catalogue. Once you have filled the fields, click on _Next_, and then on _Create Catalogue_.

![025-Create-Catalog](https://github.com/laraminones/BAE-Frontend/assets/49403564/1b8a6a14-bdd6-413c-8be2-efb73a9e2d29)
![026-Finish-Create-Catalog](https://github.com/laraminones/BAE-Frontend/assets/49403564/b13d7b92-1ad8-42e1-9a67-69f1b7dfda5e)

Sellers can also update their catalogs. To do that, click on the _Edit_ button of the catalog to open the update view.

![027-Select-Update-Catalog](https://github.com/laraminones/BAE-Frontend/assets/49403564/f3766fb5-b4c0-4ef2-b9d4-3692713e851f)

Then, update the fields you want to modify, click on _Next_ and then click on _Update Catalogue_. In this view, it is possible to change the Status of the catalogue. To start monetizing the catalogue, and make it appear in the Home you have to change its status to Launched.

![028-Update-Catalog](https://github.com/laraminones/BAE-Frontend/assets/49403564/c74c3aa9-569e-4767-a95c-e097ad018f37)
![029-Finish-Update-Catalog](https://github.com/laraminones/BAE-Frontend/assets/49403564/3d02f0ce-9eea-4082-b794-506d5aa5a201)






