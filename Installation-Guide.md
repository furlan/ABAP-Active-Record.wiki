# Welcome to Installation Guide!

## SAP Gateway Service Creation

**Step 1:** It's necessary to create a SAP Gateway service as picture bellow:

![Entity Types and Sets](entity_types_sets.JPG)

![Properties of Request Entity Type](request_prop.JPG)

![Properties of Result Entity Type](result_prop.JPG)

**Step 2:** Generate Runtime objects.

Follow Runtime Artifacts are expected (names could be slightly different):

![Runtime Artifacts](runtime_artifacts.JPG)

## ABAP Implementation

It's necessary to "install" ABAP code in the class ending `_DPC_EXT`, in the case showed above, `ZCL_ZABAP_ACTIVE_RE_01_DPC_EXT`.

**Step 3:** Redefine following methods in `ZCL_ZABAP_ACTIVE_RE_01_DPC_EXT`:

- `/IWBEP/IF_MGW_CORE_SRV_RUNTIME~CHANGESET_BEGIN`
- `/IWBEP/IF_MGW_CORE_SRV_RUNTIME~CHANGESET_END`
- `REQUESTSET_CREATE_ENTITY`
- `REQUESTSET_UPDATE_ENTITY`
- `RESULTSET_CREATE_ENTITY`
- `RESULTSET_DELETE_ENTITY`
- `RESULTSET_GET_ENTITY`
- `RESULTSET_GET_ENTITYSET`
- `RESULTSET_UPDATE_ENTITY`

Copy the content of files at ./abap into correspondent method.

Activate whole class.

## UI5 Instalation

**Step : 4** Download Files

You can clone the Github repository or [download ZIP file](https://github.com/furlan/ABAP-Active-Record/archive/master.zip).

**Step : 5** Change file ./abapActiveRecord/abapar.json to point to your service URI.

## Testing

To test your service, just open index.html file in your browser, enter your user/password for your service and you should get a screen like that:

![Success installation](sucess_install.JPG)

### Create Entity

Click on button "New Flight" and reload the page. A new flight should be created as bellow:

![Create Entity](create_entity.JPG)

### Read Value

Click on button "Read" and follow value should be retrieved in the "Price" field:

![Read Value](read_value.JPG)

### Update Entity

Enter a new numeric value into "New Price" fiel, for example 350 and click on button "Change". Reload the page and new price should be changed in the table:

![Update Entity - New price in the table](update_value.JPG)

### Delete Entity

To delete the entity created, click in the button "Delete Flight" and the flight created above will be deleted. Don't forget to reload the page.

## Feedback

For questions/comments/bugs/feature requests/wishes please create an [issue](https://github.com/furlan/ABAP-Active-Record/issues).