

# Relation types

In dbt's world, a Dremio relation can be either a `view` or a `table`. A Dremio reflection - a dataset materialization with a refresh policy - will be mapped to a dbt `materializedview` relation.

# Datasets

There are three kinds of dataset locations: external sources (RDBMS and NoSQL sources), object storage sources (datalake) and spaces. Sources are read only, datalakes are read/write and spaces can only contains views, with exceptions :

| location | can create table | can drop table | can create/drop view|
|---|---|---|---|
| external source| no | no| no|
| object storage (dbt: datalake) | if CTAS (CREATE TABLE AS) is allowed on this source | if DROP TABLE is allowed on this source  | no|
| space (dbt: database)  | Not applicable  | Not applicable  | yes  |
| distributed shared storage ($scratch source) | yes | yes | no  |


While the UI allows dots in a space's name, it is recommended that you do not use schemas with dots in their name as that will cause issues with nested space folders.


# Space Folders (dbt: Schemas)

In Dremio, folders (dbt: schemas) in spaces are recursive, like filesystem folders : `dbt.internal."my very strange folder's name"`, and dots are not allowed in sub-folder's names. For each space, there is a “root” folder, known as `no_schema`by the adapter. So, in order to materialize a models contained in the  `my_dbt_project/models/examples`a folder at the root folder of the `track17`space, one will configure it in `my_dbt_project/dbt_project.yml`as :


```
models:
  my_dbt_project:
    examples:
      +dremio_space: track17
      +space_folder: no_schema
```


This overrides what would be under the .dbt/profiles.yaml file for that project.

Note that you can also use the equivalent dbt terminology i.e. `+database: track17`, `+schema: no_schema`

Folders that do not exist will be created as long as the user running the models has the appropriate permissions. However, the space needs to be created in Dremio before running the models. Space creation should be an administrative task and dbt should only operate on already existing spaces and data lakes.


# Rendering of a relation

Because dremio accepts almost any string character in the objects' names, the adapter will double quote each part of the source.folder.identifier (dbt: database.schema.identifier) tryptic with the following rules concerning schema :



* if space folder (dbt: schema) is equal to `no_schema`, the root folder name will not be included, leading to a simple `"space"."identifier"` being rendered
* if space folder (dbt: schema) spans multiple folders, each folder's name will be double quoted, leading to `"space"."folder"."sub-folder"."sub-sub-folder"."identifier"`.


## Environments

[Jared: not sure if all this information is needed, although I tested it and it works]

A same dremio installation could handle several data environments (dev, prod, etc.). In order to group sources by environment, you can add the optional `environment` configuration in `.dbt/profiles.yml`to map data environments between Dremio and dbt :



* On Dremio: when adding a data source, add a desired prefix the name of the source. For example, if adding a Postgres data source containing ‘gold’ flight recordings data, name the data source `gold_flight_recordings`(alternatively you could go with almost any prefix: `prod`, `dev`, `bronze`, etc.).
* Add the `environment: gold` configuration in `.dbt/profiles.yml`
* In a dbt model: use  :`{{target.environment}}_flight_recordings` to resolve to `gold_flight_recordings`datasource

This way you can separately configure input sources and output `tables/views` in `object storage/spaces`.

Note that the `environment` setting is not automatically present in a dbt profile.


# ~~Materializations~~

I~~n dbt, a transformation step is called a model; defined by a SELECT statement embedded in a jinja2 template. Its FROM clause may reference source tables and/or other upstream models. A model is also the dataset resulting from this transformation - the SQL object it will be materialized in. Will it be a Common Table Expression used in downstream models ? A view ? A table ? Don't worry, just change the materialized parameter's value, and dbt will do that for you !~~ [Jared: this is dbt background knowledge - don’t need]


## Dremio's SQL specificities

Tables and views cannot coexist in a same database/datalake. So the usual dbt database+schema (equivalent to dremio_space+space_folder) configuration stands only for views. Seeds, tables, incrementals and even stored tests will use a parallel datalake+root_path (equivalent to object_storage_source+storage_path) configuration.


## Seed

A seed can be viewed as a kind of static model; defined by a csv file, this is also a kind of version controled source table. Seeds create tables in object storage only, not spaces.

| adapter's specific configuration   | type   | required   | default  |
|---|---|---|---|
| object_storage_source (dbt: datalake)  | CTAS/DROP TABLE allowed  | no  | $scratch  |
| object_storage_root_path (dbt: root_path)  | the relative path in the object storage space  | no  | no_schema  |
| file | don't name the table like the model, use that alias instead  | no  |    |



```
CREATE TABLE AS
SELECT *
FROM VALUES()[,()]
```




## View

| adapter's specific configuration   | type   | required   | default  |
|---|---|---|---|
| dremio_space (dbt: database) | space | no | @user  |
| space_root_folder(dbt: schema) | relative path in this space | no | no_schema |
| alias | don't name the view like the model, use that alias instead | no |    |


```
CREATE OR REPLACE VIEW AS
{{ sql }}
```



## Table

| adapter's specific configuration   | type   | required   | default  |
|---|---|---|---|
| object_storage_source (dbt: datalake)  | CTAS/DROP TABLE allowed  | no  | $scratch  |
| object_storage_root_path (dbt: root_path)  | the relative path in the object storage space  | no  | no_schema  |
| file | don't name the table like the model, use that alias instead  | no  |    |



```
CREATE TABLE tblname [ (field1, field2, ...) ]
[ (STRIPED, HASH, ROUNDROBIN) PARTITION BY (field1, field2, ..) ]
[ DISTRIBUTE BY (field1, field2, ..) ]
[ LOCALSORT BY (field1, field2, ..) ]
[ STORE AS (opt1 => val1, opt2 => val3, ...) ]
[ WITH SINGLE WRITER ]
[ AS select_statement ]
```



## Incremental

the <code>append</code>strategy is available in dbt when <code>dremio.iceberg.ctas.enabled=yes</code> in dremio.

| adapter's specific configuration   | type   | required   | default  |
|---|---|---|---|
| object_storage_source (dbt: datalake) | CTAS/DROP TABLE allowed source's name | no | $scratch |
| object_storage_root_path (dbt: root_path) | the relative path in the object storage space | no | no_schema |
| incremental_strategy | only append for the moment | no | append |
| on_schema_change [Jared: test this] | sync_all_columns, append_new_columns, fail, ignore | no | ignore |
| file | don't name the table like the model, use that alias instead | no  |   |

Other strategies will be implemented when dremio can `INSERT OVERWRITE` or `MERGE/UPDATE` in an iceberg table.


## Reflection

Ravjot:[ Dremio maintains physically optimized representations of source data known as Data Reflections. A Data Reflection is always associated with a single table or view, also known as its anchor.](https://docs.dremio.com/software/acceleration/reflections/)

NOTE: Reflection management requires an admin account to read the `sys.reflections` table. In your project’s yaml file, ensure the `dremio:reflections_enabled`  option is set to `true`:


```
vars:
  dremio:reflections_enabled: true
```


The table of configuration options below can be set under `vars` similar to `dremio:reflections_enabled` in your dbt_project.yml file. They can also be set in the reflection model’s sql file as such:


```
{{ config(materialized='reflection', 
          reflection_type='aggregate', 
          dimensions=['Datetime0'],
          measures=['Num3', 'Int2'], 
          computations=['COUNT','COUNT'])}}
```


The model definition will not contain a `SELECT` statement, but a simple :


```
 -- depends_on: {{ ref('my_anchor') }}
```


| adapter's specific configuration   | reflection type   | type   | required   | default  |
|---|---|---|---|---|
| reflection_type | all | raw, aggregate | no | raw  |
| display | raw | list of columns | no | all columns |
| dimensions | aggregate | list of dimension columns | no | all non decimal/float/double columns  |
| measures | aggregate | list of measure columns | no | all decimal/float/double columns  |
| computations  | aggregate | list of specific computations. This list maps directly to the list of measures. | no | SUM, COUNT for each measure.  |
| arrow_cache  | all  | is the reflection using arrow caching ?  | no  | false   |

 
## Format configuration

When creating persisted models or sources in dbt, you can specify the format of the table. For persisted models, the format configuration can be specified using a project file, a property file or a config block ()
[Model configurations | dbt Developer Hub](https://docs.getdbt.com/reference/model-configs) ). For sources, the format configuration can be specified with a project file or a property file ([Source configurations | dbt Developer Hub](https://docs.getdbt.com/reference/source-configs) ).


### **Persisted Models**

Persisted models can be created using seeds, and as tables or incremental materializations defaulting to the `iceberg` format.

When persisted models are created using seeds or as tables, they can take the following formats with the default being `iceberg`.



* `text`
* `json`
* `parquet`
* `iceberg`

**NOTE:** When persisted models are created as incremental materializations, they can **only** take the `iceberg` format.

If using the `text` format, there are additional configuration options, however note that these do not show in PDS but rather only applied when running the VDS generated from the twin strategy.

| Configuration option   | Description  |
|---|---|
| field_delimiter  | Field Delimiter Character  |
| line_delimiter  | Line Delimiter Character  |
| quote  | Character used to quote. e.g. if the field delimiter character is , and the quote character is ", using "hello, there" would ensure hello and there would not be separated.  |
| comment  | Character used for comments.  |
| skip_first_line  | Skip the first line of the file.  |
| extract_header  | Extract the column names from the first line of the file.  |
| trim_header  | Trims column names to a currently unknown number of characters.  |
| auto_generated_column_names  | Create automatic columns if no column names are specified.  |


### **Sources tables**

Sources tables can have the same formats as persisted tables, with the addition of the `excel` and `delta` (delta lake) formats.

If using the `excel` format, there are additional configuration options, however note that these do not show in PDS but rather only applied when running the VDS generated from the twin strategy.

| Configuration option   | Description  |
|---|---|
| extract_header  | Extract the column names from the first line of the file.  |
| xls  | If the file is in the xls format instead of the xlsx format. Note: This option only works for xls files.  |
| has_merged_cells  | Expands cells that have been merged in the Excel sheet.  |

## Partitioning configuration

Any materialization, except `view` or `ephemeral`, can be partitioned.

| config   | materialization   | type   | required   | default   | notes   |     |
|---|---|---|---|---|---|---|
| partition_by | all | partition columns | no | N/A - needs to be specified | Mutually exclusive with distribute_by |    |
| partition_method | all but reflection | striped, hash, roundrobin | no | striped | Only valid when used with partition_by |  |
| partition_method | reflection | striped, consolidated | no | striped | Only valid when used with partition_by |  |
| distribute_by | all but reflection (no effect on reflections) | distribution columns | no | N/A - needs to be specified | Mutually exclusive with partition_by |  |
| localsort_by | all | sort columns within partition | no | N/A - no sorting |   |  |

### Examples of `partition_by`

```
{{ config(
    materialized='table', 
    partition_by='cd_credit_rating',
    localsort_by='cd_marital_status',
    partition_method='striped'
) }}
```

```
{{ config(
    materialized='reflection', 
    reflection_type='raw', 
    partition_by='cd_credit_rating'
) }}
```

### Example of `partition_method` for All Materializations Except Reflections

```
{{ config(
    materialized='table', 
    partition_by='cd_credit_rating',
    localsort_by='cd_marital_status',
    partition_method='roundrobin'
) }}
```

### Example of `partition_method` for Reflections

```
{{ config(
    materialized='reflection', 
    reflection_type='raw', 
    partition_by='cd_credit_rating',
    partition_method='consolidated'
) }}
```

### Example of `distribute_by`

```
{{ config(
    materialized='table', 
    distribute_by=[ 'cd_credit_rating', 'cd_marital_status' ],
    localsort_by='cd_marital_status'
) }}
```

### Examples of `localsort_by`

```
{{ config(
    materialized='table', 
    partition_by='cd_credit_rating',
    localsort_by='cd_marital_status',
    partition_method='hash'
) }}
```

```
{{ config(
    materialized='table', 
    distribute_by=[ 'cd_credit_rating', 'cd_marital_status' ],
    localsort_by='cd_marital_status'
) }}
```


## Twin strategy configuration

Since tables can only be created in an object storage source and views can only be created in Dremio spaces, the adapter uses a twin strategy to determine how to handle creating a view with the same name as an existing table and vice versa. The three twin strategies are as follows:



* **allow** sql object homonyms of different types (relaxed behavior) : if a model changes relation type, the previous table or view remains.
* **prevent** sql object homonym creation, dropping the previous relation of different type if it exists : the previous table or view is dropped.
* **clone** a table relation as a view, in order to have a direct access to the model's dataset from the space layer. That time the view is neither left untouched nor dropped, but its definition is replaced with a straight `select * from {{ the_new_table_relation }}`.

| config  | materialization  | type  | required  | default |
|---|---|---|---|---|
| twin_strategy | every materialization but reflection | allow, prevent, clone | no | clone |

It should be safe as long as you don't play with `alias` and/or `file` configs.


## External queries

dremio can send native SQL to external sources set up in Dremio as a Database Source. This is known as[ "External Queries"](https://docs.dremio.com/software/data-sources/external-queries/).

External queries can be set in models with the following materializations:



* `view`
* `table`
* `incremental`

First, ensure that the `external_query` configuration option is set to `true` in the config block in the model. The SQL being ran must not use `ref()` or `source()`, instead only `[schema.]table` paths. To set which Database Source the external query uses, at least one `-- depends_on : {{ source("&lt;source_name>", "&lt;table_name>") }}` must be added to the model's SQL.

e.g.


```
{{ config(
    external_query="true",
    sql_header="/*External Query*/"
) }}

SELECT *
FROM public.countries

-- depends_on : {{ source( "external_source", "external_table") }}
```


Furthermore, in order to set what the source and source table are, a `schema.yml` file must also be created, containing the source (including name and tables).

e.g.


```
version: 2

sources:
    - name: external_source
      database: "postgres"
      tables:
          - name: external_table

```


In the example, dbt will run the following query in Dremio :


```
create or replace view "@dremio"."select_external_query" as (
    select *
      from table("postgres".external_query('

SELECT *
FROM public.countries

-- depends_on : "postgres"."external_source"."external_table"'))
  )
```



