This is a description of the Engineering Project Database format.

Table names are singular.

```SQL
CREATE TABLE charge_number (
  id INT
  name TEXT,
  PRIMARY KEY(id),
)
```

```SQL
CREATE TABLE task (
  id INTEGER, -- unique id
  name TEXT, -- name of the task
  created_by TEXT, -- email address of user
  completed_by TEXT, -- email address of user
  created_on INTEGER, -- seconds since the epoch
  completed_on INTEGER, -- seconds since the epoch
  charge_number_id INTEGER,
  parent_task_id INTEGER,
  FOREIGN KEY(charge_number_id) REFERENCES charge_number(id),
  FOREIGN KEY(parent_task_id) REFERENCES task(id),
  PRIMARY KEY("id")
);
```


```SQL
CREATE TABLE interval ( -- Tracks a start and stop time applied to a certain task
  id INTEGER, -- unique id
  task_id INTEGER, -- id of the task in the task table
  user TEXT, -- email address of the user that worked this interval
  start INTEGER, -- seconds since the epoch
  stop INTEGER, -- seconds since the epoch
  FOREIGN KEY(task_id) REFERENCES task(id)
);
```

```SQL
CREATE TABLE artifact ( -- Tracks tangible byproducts of engineering process
  id INTEGER, -- unique id
  file_name TEXT, -- the name of the file, excluding the directory but including the extension
  directory TEXT, -- the directory containing the file
);
```

