# HQ

## Subscriber

## Setting

```sql
CREATE TABLE crate.setting (
	id int8 NOT NULL,
	root_id int8 NOT NULL,
	parent_id int8 NOT NULL,
	tags jsonb NOT NULL,
	detail jsonb NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	state jsonb NOT NULL,
	CONSTRAINT setting_pk PRIMARY KEY (id)
);
CREATE INDEX setting_parent_id_idx ON crate.setting USING btree (parent_id);
CREATE INDEX setting_root_id_idx ON crate.setting USING btree (root_id);
```

## File