# tables
CAP LTER

``` r
purrr::walk(
  tables$tablename,
  ~ cat(
    glue::glue(
      "## {toupper(.x)}\n\n",
      "### Description\n\n",
      "```{{r
      table-description,
      echo = FALSE
DBI::dbGetQuery(
  conn      = pg,
  statement = \"
  SELECT
    -- table_schema,
    -- table_name,
    OBJ_DESCRIPTION(CONCAT(table_schema, '.', table_name)::regclass) AS description
  FROM information_schema.tables
  WHERE
    table_schema = 'survey200' AND
    table_name = {.x}
  ;
  \"
) |>
  knitr::kable(
    format    = \"markdown\",
    col.names = NULL
  )
      }}```\n\n",
      "### Columns\n\n",
      "```{r table-columns, echo = FALSE}```\n\n",
      "### Constraints\n\n",
      "```{r table-constraints, echo = FALSE}```\n\n"
    )
  )
)
```

## ACTIVE_ADMIN_COMMENTS

### Description

`{r       table-description,       echo = FALSE DBI::dbGetQuery(   conn      = pg,   statement = "   SELECT     -- table_schema,     -- table_name,     OBJ_DESCRIPTION(CONCAT(table_schema, '.', table_name)::regclass) AS description   FROM information_schema.tables   WHERE     table_schema = 'survey200' AND     table_name = active_admin_comments   ;   " ) |>   knitr::kable(     format    = "markdown",     col.names = NULL   )       }`

### Columns

`{r table-columns, echo = FALSE}`

### Constraints

`{r table-constraints, echo = FALSE}` \## ADMIN_USERS

### Description

`{r       table-description,       echo = FALSE DBI::dbGetQuery(   conn      = pg,   statement = "   SELECT     -- table_schema,     -- table_name,     OBJ_DESCRIPTION(CONCAT(table_schema, '.', table_name)::regclass) AS description   FROM information_schema.tables   WHERE     table_schema = 'survey200' AND     table_name = admin_users   ;   " ) |>   knitr::kable(     format    = "markdown",     col.names = NULL   )       }`

### Columns

`{r table-columns, echo = FALSE}`

### Constraints

`{r table-constraints, echo = FALSE}` \## CV_PARCEL_AMOUNT_GRASS

### Description

`{r       table-description,       echo = FALSE DBI::dbGetQuery(   conn      = pg,   statement = "   SELECT     -- table_schema,     -- table_name,     OBJ_DESCRIPTION(CONCAT(table_schema, '.', table_name)::regclass) AS description   FROM information_schema.tables   WHERE     table_schema = 'survey200' AND     table_name = cv_parcel_amount_grass   ;   " ) |>   knitr::kable(     format    = "markdown",     col.names = NULL   )       }`

### Columns

`{r table-columns, echo = FALSE}`

### Constraints

`{r table-constraints, echo = FALSE}`

description

|  |
|:---|
| The presence of features or characteristics that are reflective of human presence or activity at the study plot. |

columns

constraints
