# SQL

Draft and iterate SQL here before pushing it into Hex cells. Keep each query in its own `.sql` file so Claude can source cell content directly (`hex cells create ... --source-file sql/foo.sql`).

Conventions:

- One subfolder per notebook when the repo holds multiple.
- Parameterize with Hex-style `{{ jinja }}` placeholders where the cell will bind to inputs.
- Prefix filenames with order (`01_base.sql`, `02_aggregate.sql`) when cells have a natural sequence.
