# HQ

## Subscriber

```sql
-- crate.subscriber definition

-- Drop table

-- DROP TABLE crate.subscriber;

CREATE TABLE crate.subscriber (
	id varchar NOT NULL,
	email varchar NULL,
	"name" varchar NULL,
	phone varchar NULL,
	tags jsonb NULL,
	detail jsonb NULL,
	"time" timestamptz NULL,
	state jsonb NULL,
	relation_id varchar NULL,
	reference_id varchar NULL,
	CONSTRAINT subscriber_pk PRIMARY KEY (id)
);
CREATE INDEX subscriber_email_idx ON crate.subscriber USING btree (email);
CREATE INDEX subscriber_name_idx ON crate.subscriber USING btree (name);
CREATE INDEX subscriber_phone_idx ON crate.subscriber USING btree (phone);
```

## Setting

```sql
CREATE TABLE crate.setting (
	id varchar,
	state jsonb,
	root_id varchar,
	parent_id varchar,
	tags jsonb,
        name varchar,
	detail jsonb,
	CONSTRAINT setting_pk PRIMARY KEY (id)
);
CREATE INDEX setting_parent_id_idx ON crate.setting USING btree (parent_id);
CREATE INDEX setting_root_id_idx ON crate.setting USING btree (root_id);
```

## File