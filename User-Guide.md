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

If the user of the Business API Ecosystem has the Seller role, they will be able to monetize their products by creating, catalogues, service specifications, resource specifications, product specifications and product offerings. All these objects are managed accessing _My Offerings_ section located in the user menu.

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

## Manage service specifications

This section contains the services the seller has created.

![030-Service-Spec-Section](https://github.com/laraminones/BAE-Frontend/assets/49403564/225725f6-0b78-4496-b4d7-1997623bf411)

Additionally, it is possible to filter the shown services by its state. To do that, click on _Filter by state_ and choose the required parameters.

![031-Filter-Service-By-State](https://github.com/laraminones/BAE-Frontend/assets/49403564/9003e50a-d34f-4b61-90c9-dfe413831631)

To create a new service click on the _Add new service_ button.

![032-Select-Create-Service](https://github.com/laraminones/BAE-Frontend/assets/49403564/f577f7d6-5e5e-4301-8ea7-c7577611c9ce)

Service's creation form has three steps. On the first step, related to the service's general information, you should provide the service's name and optionally its description.

![033-Create-Service-General](https://github.com/laraminones/BAE-Frontend/assets/49403564/c9efb49e-7cba-42d5-8750-198107c8af10)

The second step is where you can (optionally) add characteristics related to the service.

![034-Create-Service-Chars](https://github.com/laraminones/BAE-Frontend/assets/49403564/78e73129-f81a-40cd-b501-35984bc78fb0)

In order to do that you should click on the _Create new characteristic_ button and a creation form will be displayed. In this form you can select the type of characteristic that you want to create (i.e. String, Number or Number Range) by clicking on the type dropdown button.

![035-Create-Service-Chars-Preview](https://github.com/laraminones/BAE-Frontend/assets/49403564/7eda8640-5727-4b0d-92c9-4863e2a638e1)
![036-Create-Service-Chars-Select-Type](https://github.com/laraminones/BAE-Frontend/assets/49403564/0d6c65bf-2c9c-43b5-84c3-9fff58e8ac42)

Once you've selected the type of characteristic that you want to create you should fill the name and description fields and add at least one value by filling its fields and clicking on the _Plus_ button next to them.

![037-Create-Service-Char-Add-Val](https://github.com/laraminones/BAE-Frontend/assets/49403564/a81c83da-ecde-4321-bc38-f93df90cd449)

Additionally you can delete any value you've created by clicking on the _Delete_ button next to the value itself and select the default value for the characteristic by clicking on the check button of the specific value (the one with the blue check next to it is the default value). 

Whenever you finish filling the characteristic's information you should click the _Save characteristic_ button.

![038-Create-Service-Save-Char](https://github.com/laraminones/BAE-Frontend/assets/49403564/8c889fdc-1eb0-432e-832a-efdf7f58a32e)

On the characteristic's list preview you can also remove any characteristic by clicking the _Delete_ button next to it.

![039-Create-Service-Char-List](https://github.com/laraminones/BAE-Frontend/assets/49403564/24cb3583-5021-4b3c-b52e-349c5b639165)

If you're done with the characteristics you can click the _Finish_ button which will lead you to the service's preview.

![040-Create-Service-Preview](https://github.com/laraminones/BAE-Frontend/assets/49403564/a7124851-728b-4866-be1c-62e15991cb79)

Finally in order to create the service click on the _Create service_ button.

Sellers can also update their services. To do that, click on the _Edit_ button of the service to open the update view.

![041-Select-update-service](https://github.com/laraminones/BAE-Frontend/assets/49403564/8166d3c6-0631-4c8a-aee1-0b13e053514d)

Then, update the fields you want to modify, click on _Next_ over the steps and then click on _Update Service_.

![042-Update-Service](https://github.com/laraminones/BAE-Frontend/assets/49403564/872a4c61-f6ad-478b-8666-2476ea925b24)
![043-Update-Service-Finish](https://github.com/laraminones/BAE-Frontend/assets/49403564/a57a47ce-91bc-496c-976b-bdfbec513c51)

## Manage resource specifications

This section contains the resources the seller has created.

![044-Resource-Specs](https://github.com/laraminones/BAE-Frontend/assets/49403564/86ceb1be-7b49-4e6f-be73-c19ab463bb63)

Additionally, it is possible to filter the shown resources by its state. To do that, click on _Filter by state_ and choose the required parameters.

![045-Filter-Resources-By-state](https://github.com/laraminones/BAE-Frontend/assets/49403564/350cbeca-4229-4111-9f9f-d67bac115b8e)

To create a new service click on the _Add new resource_ button.

![046-Select-Create-Resource](https://github.com/laraminones/BAE-Frontend/assets/49403564/bb1b61a2-8b8b-469a-9598-0ed4e66496e3)

Resource's creation form has three steps. On the first step, related to the resource's general information, you should provide the resource's name and optionally its description.

![047-Create-Resource-General](https://github.com/laraminones/BAE-Frontend/assets/49403564/e823e2f4-e79a-46b2-83db-81bb18055f5a)

The second step is where you can (optionally) add characteristics related to the resource.

![048-Create-Resource-Chars](https://github.com/laraminones/BAE-Frontend/assets/49403564/f8c60041-199d-46af-bee7-0fc06c5a5139)

In order to do that you should click on the _Create new characteristic_ button and a creation form will be displayed. In this form you can select the type of characteristic that you want to create (i.e. String, Number or Number Range) by clicking on the type dropdown button.

![049-Create-Resource-Chars-Form](https://github.com/laraminones/BAE-Frontend/assets/49403564/4daa5101-905f-4227-b83e-e7d0aec458f9)
![036-Create-Service-Chars-Select-Type](https://github.com/laraminones/BAE-Frontend/assets/49403564/0d6c65bf-2c9c-43b5-84c3-9fff58e8ac42)

Once you've selected the type of characteristic that you want to create you should fill the name and description fields and add at least one value by filling its fields and clicking on the _Plus_ button next to them.

![050-Create-Resource-Add-Value](https://github.com/laraminones/BAE-Frontend/assets/49403564/e5b5429e-68af-4cf0-86bb-6e2f44500190)

Additionally you can delete any value you've created by clicking on the _Delete_ button next to the value itself and select the default value for the characteristic by clicking on the check button of the specific value (the one with the blue check next to it is the default value).  

Whenever you finish filling the characteristic's information you should click the _Save characteristic_ button.

![051-Create-Resource-Save-Char](https://github.com/laraminones/BAE-Frontend/assets/49403564/5e899d74-421a-44f8-8281-3433b23d0837)

On the characteristic's list preview you can also remove any characteristic by clicking the _Delete_ button next to it.

![052-Create-Resource-Char-List](https://github.com/laraminones/BAE-Frontend/assets/49403564/f226655b-474c-4148-82df-0e5493c1916c)

If you're done with the characteristics you can click the _Finish_ button which will lead you to the resource's preview.

![053-Create-Resource-Preview](https://github.com/laraminones/BAE-Frontend/assets/49403564/6fa997fd-5323-46ae-b340-0b2966eeefd6)

Finally in order to create the resource click on the _Create resource_ button.

Sellers can also update their resources. To do that, click on the _Edit_ button of the resource to open the update view.

![054-Select-Update-Resource](https://github.com/laraminones/BAE-Frontend/assets/49403564/8c6cb385-cb48-4498-833b-cf2f524b9d3f)

Then, update the fields you want to modify, click on _Next_ over the steps and then click on _Update Resource_.

![055-Update-Resource](https://github.com/laraminones/BAE-Frontend/assets/49403564/7fedcc62-33cc-478b-afec-820353bb49af)
![056-Update-Resource-Preview](https://github.com/laraminones/BAE-Frontend/assets/49403564/7bfe3649-8fff-4179-a769-7cc3351de478)

## Manage product specifications

Product Specifications represent the product being offered, both digital and physical. To list your product specifications go to _My Offerings_ section and click on _Product Specifications_.

![057-Product-Specifications](https://github.com/laraminones/BAE-Frontend/assets/49403564/b71a253d-cdd1-40f2-9312-1b6d235a0dc6)

In the same way as catalogues, services and resources, product specifications can be filtered by state by clicking on _Filter by state_ and choosing the appropriate properties.

![058-Product-Spec-Filters](https://github.com/laraminones/BAE-Frontend/assets/49403564/806fe89e-29dc-401d-be0d-befbd940eeaa)

To create a new product specification click on _Add new product specification_.

![059-Select-Create-Product](https://github.com/laraminones/BAE-Frontend/assets/49403564/e9141bb7-8616-4094-9d65-6445335024a4)

As it happened with services and resources, the product specification creation form has several steps.

In the displayed view, provide the general information of the product spec. including its name, version, and an optional description. In addition, you have to include the product brand (Your brand), and an ID number which identifies the product in your environment. Then, click on _Next_.

![060-Create-Product-General](https://github.com/laraminones/BAE-Frontend/assets/49403564/7ef6e6ec-6148-4791-ba52-ec4ebfa1ce3d)

In the next step, you can choose whether your product specification is a bundle or not. Product bundles are logical containers that allow you to sell multiple products as if it were a single one. Once you have selected the right option click on _Next_.

![061-Create-Product-Bundle](https://github.com/laraminones/BAE-Frontend/assets/49403564/94cac980-45e7-4703-a4f7-d1177da1fcaa)

If you have decided to create a bundle, you will be required to choose 2 or more product specs to be included in the bundle. You can select the products that you want to add to the bundle by clicking the check button next to them.

![062-Create-Product-Spec-Bundle-Select](https://github.com/laraminones/BAE-Frontend/assets/49403564/58a8e070-5521-4a27-a86c-eff4794d5d94)

The next step in the creation of a product is including its compliance profile.

![063-Create-Product-Compliance](https://github.com/laraminones/BAE-Frontend/assets/49403564/086d6703-9b73-466d-9158-514b54ed705e)

For including a certification to the compliance profile you should click the _Add Compliance Profile_ button and then the _Plus_ button next to the certification that you want to add.

![064-Create-Product-Compliance-Dropdown](https://github.com/laraminones/BAE-Frontend/assets/49403564/c8cf388c-24fd-4c21-8077-dd0c3261219a)

Once you've selected the certification you should fill its value field by adding a link to the certification archive or, alternatively, you can click the _Upload_ button and upload the certification archive from your computer.

![065-Create-Compliance-Add-Value](https://github.com/laraminones/BAE-Frontend/assets/49403564/68efb825-84f4-4981-a66d-5417174df997)
![066-Create-Compliance-Upload](https://github.com/laraminones/BAE-Frontend/assets/49403564/d7eacccf-ac80-468e-be25-41c0dc7c35ef)

Whenever you've finished adding certifications you should click on _Next_ button.

![067-Create-Product-Compliance-Preview](https://github.com/laraminones/BAE-Frontend/assets/49403564/f34b3b86-2075-4aa4-99a6-f3d25cf07fa9)

The next step in the creation of a product is including its characteristics. For including a new characteristic click on _Create new characteristic_ and a creation form will be displayed.

![068-Create-Product-Chars](https://github.com/laraminones/BAE-Frontend/assets/49403564/5fbe9d4c-8af8-427d-9cd0-4c1c45e5bb65)

In this form you can select the type of characteristic that you want to create (i.e. String, Number or Number Range) by clicking on the type dropdown button.

![069-Create-Product-Chars-Form](https://github.com/laraminones/BAE-Frontend/assets/49403564/4c8bca4d-7716-4af4-adf8-cfc585dfe3b1)
![036-Create-Service-Chars-Select-Type](https://github.com/laraminones/BAE-Frontend/assets/49403564/0d6c65bf-2c9c-43b5-84c3-9fff58e8ac42)

Once you've selected the type of characteristic that you want to create you should fill the name and description fields and add at least one value by filling its fields and clicking on the _Plus_ button next to them.

![070-Create-Product-Chars-Add-Value](https://github.com/laraminones/BAE-Frontend/assets/49403564/12318683-f686-490e-a471-988c2f28744c)

Additionally you can delete any value you've created by clicking on the _Delete_ button next to the value itself and select the default value for the characteristic by clicking on the check button of the specific value (the one with the blue check next to it is the default value). 

Whenever you finish filling the characteristic's information you should click the _Save characteristic_ button.

![071-Create-Product-Save-Char](https://github.com/laraminones/BAE-Frontend/assets/49403564/506605b7-99c6-46c8-b78c-4ec3211e755f)

On the characteristic's list preview you can also remove any characteristic by clicking the _Delete_ button next to it.

![072-Create-Product-Chars-Preview](https://github.com/laraminones/BAE-Frontend/assets/49403564/c9d83b73-dc67-4a69-ac67-477f1a44dce3)

If you're done with the characteristics you can click the _Next_ button.

In the next step you can add as many resources as you want to the product by clicking on the check button next to them and then click _Next_.

![073-Create-Product-Resources](https://github.com/laraminones/BAE-Frontend/assets/49403564/e526ccaf-64a6-488a-9f22-78e4b4d4eaf9)

The same way as in the previous step, in this step you can add services to the product.

![074-Create-Product-Services](https://github.com/laraminones/BAE-Frontend/assets/49403564/1139b555-ac6d-49c6-9892-ad4aad684a9b)

In the next step you can include a picture for your product and add as many files (such as images, PDF documentation, etc.) as you want to the product as attachments.

![075-Create-Product-Attachment](https://github.com/laraminones/BAE-Frontend/assets/49403564/b240c056-a04b-4255-abd1-07be6103b6de)

If you want to add a picture for your product you have two options, providing an URL pointing to the picture or directly uploading it.

![076-Create-Product-Attachment-Image](https://github.com/laraminones/BAE-Frontend/assets/49403564/21804c9a-57b3-4cc5-b232-112fcf3cc11e)

If you want to add other files you can do it by clicking on the _Add new attachment_ button. Here you should fill the attachment's name and upload the file. Once provided click _Save attachment_.

![077-Create-Product-Attachment-File-Form](https://github.com/laraminones/BAE-Frontend/assets/49403564/6c512fa8-eae7-42f1-ac05-a1cedab87083)

![078-Create-Product-Attachment-Save](https://github.com/laraminones/BAE-Frontend/assets/49403564/962a2a66-4e47-4ef6-9240-91b69d49bce5)

Additionally you can remove added attachments by clicking the _Delete_ button next to it. 

Whenever you've finished adding attachments click _Next_.

![079-Create-Product-Attachment-Next](https://github.com/laraminones/BAE-Frontend/assets/49403564/ad968cba-c459-4285-beb5-47d6ebb0f2d0)

In the next step, you can specify relationships of the product you are creating with other of your product specs.

![080-Create-Product-Relationships](https://github.com/laraminones/BAE-Frontend/assets/49403564/019bbd2e-99b6-4e5d-bbf0-78a814461d41)

If you want to add any relationship to your product click _Add new relationship_. 

![081-Create-Product-Relationship-Create](https://github.com/laraminones/BAE-Frontend/assets/49403564/88ae9625-6f29-4a7a-a192-c6e2d82e6817)

You should select the relationship's type by clicking on the _Relationship Type_ dropdown and the product with the product to created will be related by clicking on its row on the table. Once you're done click _Save Relationship_.
![082-Create-Product-Select-Rel-Type](https://github.com/laraminones/BAE-Frontend/assets/49403564/55cc0e5f-d62b-4953-b246-7f8ce74438b6)
![083-Create-Product-Save-Rel](https://github.com/laraminones/BAE-Frontend/assets/49403564/ce9495ef-7063-4572-8573-b1847cc80805)

Whenever you've finished adding relationships to the product click _Finish_.

![084-Create-Product-relationship-Finish](https://github.com/laraminones/BAE-Frontend/assets/49403564/bd758943-2278-452a-a9a7-8f8baef65d27)

In the last step a review of the product to create is shown. If everything is okay click _Create product_.

![085-Create-Product-Preview1](https://github.com/laraminones/BAE-Frontend/assets/49403564/8afc5978-d677-4e88-aba4-a4b85d07bc97)
![086-Create-Product-Preview2](https://github.com/laraminones/BAE-Frontend/assets/49403564/86a22a85-5213-49b6-ae6d-5a9163ae2a03)
![087-Create-Product-Preview3](https://github.com/laraminones/BAE-Frontend/assets/49403564/6c01430b-0beb-4bea-a6cd-f878a53f313b)

Sellers can update their products. To do that click the _Edit_ button next to the product specification to be updated.

![088-Select-Update-Product](https://github.com/laraminones/BAE-Frontend/assets/49403564/ea5ba528-3265-4561-9325-d74141b6a6df)

Update the required values, click over _Next_ buttons (or directly on the step that you want to go) and once you've finished click on _Update product_. Note that for start selling an offering that includes the product specification you will be required to change its status to Launched.

![089-Update-Product](https://github.com/laraminones/BAE-Frontend/assets/49403564/c0df9f6b-1281-4b09-904f-6f1c893cb2cb)

Additionally on the update product view you can verify the product's certificates by clicking the _Verify Certificates_ button.

![090-Update-Product-Verify-Certs](https://github.com/laraminones/BAE-Frontend/assets/49403564/2642e2e7-6b75-4f3e-a38f-8039c6b99862)

## Manage Product Offerings

Product Offerings are the entities that contain the pricing models and revenue sharing info used to monetize a product specification. To list your product offerings, go to _My Offerings_ section and click on _Offer_.

![091-Product-Offerings](https://github.com/laraminones/BAE-Frontend/assets/49403564/c1fba9f6-179d-4f4d-9324-bd8e7fd1dcd7)

The existing product offerings can be filtered by state clicking on _Filter by state_ and choose the appropriate properties.

![092-Offer-Filters](https://github.com/laraminones/BAE-Frontend/assets/49403564/7f6f3328-51aa-4482-8d2e-92a5d412d6fb)

To create a new offering click on _Add new product offer_.

![093-Select-Create-Offer](https://github.com/laraminones/BAE-Frontend/assets/49403564/c99b9e1f-5f3c-496c-9fce-5091b81b6079)

![094-Create-Offer-General](https://github.com/laraminones/BAE-Frontend/assets/49403564/2dafe06c-da5d-4c94-91e3-711ad8d9f7b2)

In the displayed form, include the basic info of the offering. Including, its name, version and an optional description. Once the information has been provided click on _Next_.

![095-Create-Offer-GeneralDone](https://github.com/laraminones/BAE-Frontend/assets/49403564/56688368-79f3-489a-98f3-e41c8071f8b6)

In the next step, you can choose whether your offering is a bundle or not. In this case, offering bundles are logical containers that allow you to provide new pricing models when a set of offerings are acquired together. Once selected click on _Next_.

![096-Create-Offer-Bundle](https://github.com/laraminones/BAE-Frontend/assets/49403564/0e4c170b-6062-4b71-bb46-52f9bf9443cb)

If you want to create a bundle you will be required to include at least two bundled offerings.

![097-Create-Offer-Bundle-Selected](https://github.com/laraminones/BAE-Frontend/assets/49403564/854da96e-6f4f-4a28-bae7-e59c2f07ab86)

In the next step you have to select the product specification that is going to be monetized in the current offering. Once selected click on _Next_.

![098-Create-Offer-ProdSpec](https://github.com/laraminones/BAE-Frontend/assets/49403564/9fa60cd6-e122-463a-a647-3e643f564193)

Then, you have to select the catalogue where you want to publish you offering and click on _Next_.

![099-Create-Offer-Catalog](https://github.com/laraminones/BAE-Frontend/assets/49403564/a3ebed14-6512-4876-993b-92f9365312fb)

In the next step, you can optionally choose categories for you offering. Once done, click on _Next_.

![100-Create-Offer-Categories](https://github.com/laraminones/BAE-Frontend/assets/49403564/5c25a006-4370-45c3-913a-fc36dc4e0be7)

Next, it is possible to include the License or terms and conditions to be applied to the offering being created. In order to do that click the _Create License_ button, fill the fields and click _Next_ once you're done.

![101-Create-Offer-License](https://github.com/laraminones/BAE-Frontend/assets/49403564/6107ff78-5ba8-4560-97af-6cbd23dc5cd5)
![102-Create-Offer-License](https://github.com/laraminones/BAE-Frontend/assets/49403564/3d570803-59fb-4285-bf67-d42a9ad4ed9c)

The next step is the most important for the offering. In the displayed form you can create different price plans for you offering, which will be selectable by customers when acquiring the offering. If you do not include any price plan the offering it is considered free.

To include a new price plan the first step is clicking on _New Price Plan_.

![103-Create-Offer-Price-Plans](https://github.com/laraminones/BAE-Frontend/assets/49403564/19d62bcb-e91b-4925-9ec2-e621daffe743)

For creating the price plan, you have to provide a name, and an optional description. Then, you have to choose the type of price plan between the provided options.

The available types are: one time for payments that are made once when purchasing the offering, recurring for charges that are made periodically (e.g a monthly payment), usage for charges that are calculated applying the pricing model to the actual usage made of the acquired service and custom for price models that don't fit on any of the price types mentioned before.

Note: Whenever you add a custom price to the offer you'll only be able to add custom price models. On the other hand, if you add any of the other pricing models then you won't be able to add a custom one.

If you choose custom, you only have to add the price name and its description.

![106-Create-Offer-Price-Custom](https://github.com/laraminones/BAE-Frontend/assets/49403564/d8cb711f-e631-4f62-b5a3-a9d3467fb693)

Once you're done click _Save price_.

![107-Create-Offer-Price-Custom-List](https://github.com/laraminones/BAE-Frontend/assets/49403564/a12cc21f-0f00-4df1-a252-d525e5a804dc)

If you choose one time, you have to provide the price and the currency. Once you're done click _Save price_.

![108-Create-Offer-OneTime](https://github.com/laraminones/BAE-Frontend/assets/49403564/13f36b0b-7789-40b8-9189-87122896d261)

If you choose recurring, you have to provide the price, the currency, and the period between charges. Once you're done click _Save price_.

![109-Create-Offer-Recurring](https://github.com/laraminones/BAE-Frontend/assets/49403564/3ec7794c-bfbe-430b-b412-8a6e7665f8b5)

If you choose usage, you have to provide the unit to be accounted, the currency, and the price per unit. Once you're done click _Save price_.

![110-Create-Offer-Usage](https://github.com/laraminones/BAE-Frontend/assets/49403564/ab238c4a-5a8c-4f03-b2e6-4c56085b44ba)

In addition to the basic pricing models it is possible to include price alterations using the Price Alteration section. In this regard, it is possible to provide two types of alterations: (1) Price components, enable to extend the model with a complementary pricing (e.g an initial or recurring fixed payment in a usage model). (2) fees and discounts, which are applied to the original model when some condition is satisfied (e.g a 2% discount when more that 10k calls has been made)

![111-Create-Offer-PriceAlter1](https://github.com/laraminones/BAE-Frontend/assets/49403564/022cb7d8-536e-4c5d-9766-61af5eca94ff)
![112-Create-Offer-PriceAlter2](https://github.com/laraminones/BAE-Frontend/assets/49403564/3fd9412c-d84a-414a-86d4-545028755516)

You can update or remove plans by clicking on the corresponding action button.

![113-Create-Offer-Prices-List](https://github.com/laraminones/BAE-Frontend/assets/49403564/2270c805-c78f-47ca-8013-3b66bf74589b)

Once you have created you pricing model click on _Next_.

In the last step a review of the offer to create is shown. If everything is okay click _Finish_.

![114-Create-Offer-Review1](https://github.com/laraminones/BAE-Frontend/assets/49403564/a713b538-4e9a-431a-a764-4391d1c5342b)
![115-Create-Offer-Review2](https://github.com/laraminones/BAE-Frontend/assets/49403564/e10795f0-fd6c-439b-b51f-a8108d949fe7)

Sellers can also edit their offerings. To do that click on the _Edit_ button next to the offering to be updated.

![116-Select-Update-Offer](https://github.com/laraminones/BAE-Frontend/assets/49403564/0db21557-37e0-45c4-8813-40f2e8512f59)

In the displayed form, update the required values, click over _Next_ buttons (or directly on the step that you want to go) and once you've finished click on _Update offer_. Note that for start selling you offering you have to update its status to Launched.

![116-Update-Offer](https://github.com/laraminones/BAE-Frontend/assets/49403564/c790628f-63dd-403f-9341-00a10e49d245)
![117-Update-Offer-Review1](https://github.com/laraminones/BAE-Frontend/assets/49403564/f2364573-6bb3-40ee-b0ba-14fcdec6cf0b)
![118-Update-Offer-Review2](https://github.com/laraminones/BAE-Frontend/assets/49403564/f5c49809-ee7c-4166-889f-3cd511c4f4f9)

# Customer

All of the users of the system have by default the Customer role. Customers are able to create orders for acquiring offerings.

_Note: At this moment the purchase of offerings is disabled, so the Customers can just navigate over the marketplace._

## List Available Offerings

All the available (Launched) offerings appear in the _Search_ page of the website, so they can be seen by customers.

![119-Search](https://github.com/laraminones/BAE-Frontend/assets/49403564/7211f12a-b7d9-4caa-a37e-4729d81d6d40)

Customers can search offerings by keyword using the provided search bar and filter the shown offerings by category using the categories dropdown and choosing the wanted ones.

![120-Search-Filtered](https://github.com/laraminones/BAE-Frontend/assets/49403564/f9c38d7a-8621-4ef5-98c6-1df96ff3c749)

Customers can open a small review of the offer by clicking on _View Details_.

![121-Search-Select-View-Details](https://github.com/laraminones/BAE-Frontend/assets/49403564/c95fe395-4e9e-4067-a050-fdabba92a159)
![122-Search-Offer-Review](https://github.com/laraminones/BAE-Frontend/assets/49403564/06006985-54c6-42eb-946d-912d6d1f6040)

If you want to access offer's full information you can click on _View Details_ in the shown modal or just clicking on the image of the offer's main card. This will lead you to the offer's detail view. In it is shown the general info about the offering and its included product, its compliance profile, the price plans of the offering, the characteristics of the product, the product's attachments, product's license and the existing relationships.

![123-Product-Details](https://github.com/laraminones/BAE-Frontend/assets/49403564/25cad854-41bb-46c5-ab13-454e36e4bc2a)
![124-Product-Details-Compliance](https://github.com/laraminones/BAE-Frontend/assets/49403564/edcf4eaf-c45c-4fb2-ad97-fd301352d3a5)
![125-ProductDetails-Price-Chars-Attach](https://github.com/laraminones/BAE-Frontend/assets/49403564/6434e446-7c1e-4e81-8891-7665f6551afb)
![126-ProductDetails-License-Rels](https://github.com/laraminones/BAE-Frontend/assets/49403564/3da077ca-6e05-4d4d-9455-228b9defd7de)

Additionally, customers can select a specific catalogue of offerings. In order to do that they should click the _Catalogues_ button on the main website's header. In this view the existing catalogues will appear a list of cards, you can access to one specific catalogue by clicking on its card (e.g. click on "Computing Services" catalog). This will lead you to a search view with the same behavior as the main one explained before but filtered by the catalog shown on its breadcrumb.

![127-Search-Catalogues](https://github.com/laraminones/BAE-Frontend/assets/49403564/dd5ac3f0-b062-47ef-9e48-9067ce66d8e0)
![128-Search-Catalogues-Computing](https://github.com/laraminones/BAE-Frontend/assets/49403564/9894a129-5ffe-4219-9c8c-5bd26720747f)

## Home page

Finally, the customers can also checkout the information provided on the website's home page.

The first thing that appears on the home page is it's banner which has two buttons in it: (1) _Learn More_ button which leads to the project's website and (2) _Watch video_ button which leads to a project's informative video.

Right under the banner, there is a search bar. Here you can write whatever keyword you want to search by and then when you click the search button this will lead you to the _Search_ page filtering the offerings by that keyword.

The next section is the _How It Works_ section which explains what customers and providers can do over the website. The _Contact Us_ buttons on this section will lead you to an easy application form in order to join the project. The _Explore the Catalogue_ button will lead you to the _Search_ page.

![129-HomePage1](https://github.com/laraminones/BAE-Frontend/assets/49403564/179e2f06-0a55-4674-a0ff-ea54d555d4ba)

Right under the last section is the _Featured offerings_ section which shows a small portion of the available offerings on the website. (Note that this cards behave the same way as the ones on the _Search_ page.)

![130-HomePage2](https://github.com/laraminones/BAE-Frontend/assets/49403564/3b9f89b0-8456-427b-a1ea-f21137424393)

The next thing on the Home page is the _Platform benefits_ section which basically shows a list of benefits that this platform offers.

![131-HomePage3](https://github.com/laraminones/BAE-Frontend/assets/49403564/e753ab02-2715-410f-9e25-6a7aa854025c)

The last section of the Home page is the _Explore the Distributed Open Marketplace Project_ section which shows some information about the project.

![132-HomePage4](https://github.com/laraminones/BAE-Frontend/assets/49403564/e0937e80-dc66-4cdb-aa54-c78100fb4621)
