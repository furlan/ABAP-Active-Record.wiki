# ABAP Active Record Kick-off Post - ABAP Community Feedback

Inspired by the [Ruby on Rails Active Record](http://guides.rubyonrails.org/active_record_basics.html), I started to work on an idea to replicate the concept of Active Record in SAPUI5. This post it to present that idea to community and get feedback. So comments are  welcome.

I published entire project at [Github](https://github.com/furlan/ABAP-Active-Record) and pull requests are very welcome as well.

> Note: I spend some time thinking if it's fits better here or on [SAPUI5 Developer Center](http://scn.sap.com/community/developer-center/front-end) community. Then I decide to write two posts. If you want to see the project from SAPUI5 perspective, check this [blog](http://scn.sap.com/community/developer-center/front-end/blog/2016/01/27/abap-active-record-kick-off-post--sapui5-community-feedback), otherwise keep reading.

## Motivation

Imagine that you need to retrieve some records for a given sales order type from VBAK table. Later in the program you need to retrieve a set of materials from MARA table. Then some company code details from T001 table. Then deliveries from LIKP table. If you are using SAP Gateway, you need to create a service or entity type for each one of those requests.

In order to avoid to create a new SAP Gateway service or entity type/set for simple retrieval records from SAP tables, the ABAP Active Record give direct access into the SAP tables in a very simple way.

It’s not the goal of this project to replace all programming at back-end, but avoid create new SAP Gateway objects just for some “incidental” table access.

## How It Works

Suppose you need to retrieve all prices for flights of Lufthansa (LH) and connection 2402 from SFLIGHT table.

First, in SAPUI5 code create ABAP Active Record object:

`var oARModel = new abapActiveRecord.ARModel();`

Then, retrieve a data set (JSON) from ABAP Stack, choosing table, fields and filter

`var oFlightsTable = oARModel.aarGetEntitySet('SFLIGHT', ["CARRID", "CONNID", "FLDATE", "PRICE"], {carrid: "LH", connid: "2402"});`

Done.

Here is the JSON Model returned by _aarGetEntitySet_ method call above:

    {"SFLIGHT":[
    {"CARRID":"LH","CONNID":"00002402","FLDATE":"08/21/1997","PRICE":"555,00"},
    {"CARRID":"LH","CONNID":"00002402","FLDATE":"08/22/1997","PRICE":"590,00"},
    {"CARRID":"LH","CONNID":"00002402","FLDATE":"08/25/1997","PRICE":"490,00"},
    {"CARRID":"LH","CONNID":"00002402","FLDATE":"08/30/1997","PRICE":"485,00"}
    ]}

Repeat the same procedure for any other SAP table (SPFLI, MAKT, BKPF, T001W etc.). No auto-generate code is necessary. Just call proper methods with proper parameters.

## Under the Hood

### SAP Gateway
It's only necessary to create one generic service at SAP Gateway that will respond all requests for any table!

There are two entity types: **request** and **result**, with their entity sets. 

- **request** is responsible to receive all information about database operation, like table name, fields to be selected and filter conditions.
- **result** is responsible to process all information entered using **resquest** calls and execute desired operation.

The whole transation is executed using batch processing. 

`var oFlightsTable = oARModel.aarGetEntitySet('SFLIGHT', ["CARRID", "CONNID", "FLDATE", "PRICE"], {carrid: "LH", connid: "2402"});`

For example, for the _aarGetEntitySet_ method call above, it's necessary follow requests:
- first **request** (POST method) call to pass operation and SAP Table name;
- 4 **request** (PUT method) calls to pass all 4 fields to be retrieved;
- 2 **request** (PUT method) calls to pass 2 filter conditions and 
- last **result** (GET method) call to retrieve all information from database selection.

It's necessary 8 requests in total for this example called in the same transaction (batch).

Here is the return of **result** entity set method:

	<model>SFLIGHT</model>
	<field>CARRID</field>
	<value>LH</value>
	<model>SFLIGHT</model>
	<field>CONNID</field>
	<value>2402</value>
	<model>SFLIGHT</model>
	<field>FLDATE</field>
	<value>08/21/1997</value>
	...

### ABAP

In ABAP side, I implement proper methods for very dynamic Open SQL calls. For more information, you check the [ABAP](https://github.com/furlan/ABAP-Active-Record/tree/master/abap) methods implementation.

Here is the list of methods implemented in ABAP in order to process database retrieval:

- REQUESTSET_CREATE_ENTITY

Called in the begginig of all transactions. It's responsible to define the table name and operation.  

- REQUESTSET_UPDATE_ENTITY

Receive all parameters to build dynamic database operation. 

- RESULTSET_CREATE_ENTITY

Used in _aarCreate_ method (PUT) and execute INSERT SQL command.

- RESULTSET_DELETE_ENTITY

Used in _aarDelete_ method (DELETE) and execute DELETE SQL command.

- RESULTSET_GET_ENTITY

Used in _aarGetSingleValue_ method (GET) and execute SELECT SINGLE SQL command.

- RESULTSET_GET_ENTITYSET

Used in _aarGetEntitySet_ method (GET) and execute SELECT SQL command.

- RESULTSET_UPDATE_ENTITY

Used in _aarUpdate_ method (PUT) and execute UPDATE SQL command.

### Sequence Calls

Just as an example, here is the sequence of calls necessary to retrieve a set of records for SFLIGHT table:

`var oFlightsTable = oARModel.aarGetEntitySet('SFLIGHT', ["CARRID", "CONNID", "FLDATE", "PRICE"], {carrid: "LH", connid: "2402"});`

All calls bellow are result of a batch request from SAPUI5.

1. Call **REQUESTSET_CREATE_ENTITY** to start the proceesing and define some parameters.
2. For each field in the list (i.e. `["CARRID", "CONNID", "FLDATE", "PRICE"]`) calls **REQUESTSET_UPDATE_ENTITY** and store all values in an internal table.
3. For each property in the object (i.e. `{carrid: "LH", connid: "2402"}`) calls **REQUESTSET_UPDATE_ENTITY** and store all filters to be used in WHERE clause in an internal table.
4. At the end of processing, call **RESULTSET_GET_ENTITYSET** to execute the dynamic SELECT command and return the entityset with a list of all fields.

Here is the list on parameters internal table for the method call above:

![Filter Internal Table](https://raw.githubusercontent.com/wiki/furlan/ABAP-Active-Record/pics/filter_itab.JPG)

Based on that parameters dynamic select is called like bellow:

    * --- all dynamic retrieve
        TRY.
            SELECT (it_fields)
            INTO TABLE <dyn_table>
            FROM (me->ddic_table)
            WHERE (it_where).
          CATCH cx_root.
            RAISE EXCEPTION TYPE /iwbep/cx_mgw_tech_exception.
        ENDTRY.

## Feedback

I started this project to share my idea and the initial proof of concept. I'm not consider ready to be used in production and improvements are needed. However, in the pure open source spirit, I decided to share my idea and receive feedback from the community.

