# Rationale

Postgres has been able to handle JSON in its queries since version 9.2.
We're making use of this functionality so we can both:
- Have the flexibility for the frontend to store the data it wants
- Issue relational queries on the backend

Postgres JSONB operators can be found here:
<https://www.postgresql.org/docs/14/functions-json.html>

Although sqlalchemy does support [dealing with these operators](https://docs.sqlalchemy.org/en/20/dialects/postgresql.html#sqlalchemy.dialects.postgresql.JSONB),
it doesn't come with concrete examples.

In this document, we attempt to capture some usage patterns that the
backend currently make use of.


# Filtering on jsonb field

## Single level indexing
In this example, we wee the base case where we just want to filter based on the value of some
key at the root of the a jsonb object/column named 'data'.


```python
import app.repl_prep
from app.core.db_session import DbSession
from app.core.helpers.db_model_helper import printSQL
from app.core.nonce import get_nonce_by_email


with DbSession() as sess:
    q =  (sess.query(DbNonce)
            .filter(DbNonce.purpose == "user-invite")
            .filter(DbNonce.data["email"].astext == "someone@somehwere.com"))

    printSQL(q, True)
```

Generated SQL statement:
```sql
SELECT nonces.id, nonces.code, nonces.purpose, nonces.expire_at, nonces.data, nonces.created_at
FROM nonces
WHERE nonces.purpose = 'user-invite'
AND (nonces.data ->> 'email') = 'someone@somehwere.com'

```

## Nested indexing
In this example, we see that we can simply index multiple times into a json object and perform filtering
based on its value.

```python
import app.repl_prep
from sqlalchemy import DateTime, cast, func
from app.core.db_models import DbTenancy
from app.core.db_session import DbSession
from app.core.helpers.db_model_helper import printSQL

with DbSession() as sess:
    q =  (sess.query(DbTenancy)
            .filter(DbTenancy.data['status'].astext == 'activated')
            .filter(cast(DbTenancy.data['schedule']['lease_start_at'].astext, DateTime) <= func.now())
            .filter(cast(DbTenancy.data['schedule']['lease_end_at'].astext, DateTime) >= func.now()))

    printSQL(q, True)

```

Generated SQL statement:
```sql
SELECT tenancies.id, tenancies.data, tenancies.updated_at, tenancies.created_at, tenancies.archived, tenancies.archived_at, tenancies.unit_id, tenancies.tenant_org_id, tenancies.property_management_org_id, tenancies.property_manager_user_id
FROM tenancies
WHERE (tenancies.data ->> 'status') = 'activated'
AND CAST((((tenancies.data -> 'schedule')) ->> 'lease_start_at') AS TIMESTAMP WITHOUT TIME ZONE) <= now()
AND CAST((((tenancies.data -> 'schedule')) ->> 'lease_end_at') AS TIMESTAMP WITHOUT TIME ZONE) >= now()
```

## Containment queries

Here, we're expecting 'data' to be in the shape:
```json
{
    'role': ['role1', 'role2', 'role3']
}
```
To query for Org memberships with a specific role, we can do the following:


```python
import app.repl_prep
from app.core.db_session import DbSession
from app.core.db_models import DbOrgMembership
from app.core.helpers.db_model_helper import printSQL

with DbSession() as sess:
    q =  (sess.query(DbOrgMembership)
            .filter(DbOrgMembership.data.contains({'role':['property_manager']})))

    printSQL(q)
```

Generated SQL statement:
```sql
SELECT org_memberships.org_id, org_memberships.user_id, org_memberships.data, org_memberships.updated_at, org_memberships.created_at, org_memberships.invite_status
FROM org_memberships
WHERE org_memberships.data @> %(data_1)s
```

