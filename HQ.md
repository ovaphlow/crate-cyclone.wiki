# HQ

## Subscriber

## Setting

```sql
CREATE TABLE crate.setting (
	id varchar,
	state jsonb,
	root_id varchar,
	parent_id varchar,
	tags jsonb,
	detail jsonb,
	CONSTRAINT setting_pk PRIMARY KEY (id)
);
CREATE INDEX setting_parent_id_idx ON crate.setting USING btree (parent_id);
CREATE INDEX setting_root_id_idx ON crate.setting USING btree (root_id);
```

## File