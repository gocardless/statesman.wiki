Statesman 1.2.0 adds support for a `most_recent` column on the transition model, which can greatly speed up query times for finding all models in a given state or displaying the current state on an index view. The `most_recent` column will be added by default for new transition classes.

All queries are backwards-compatible, but if you want to benefit from the speedup for your existing state machines you can add the `most_recent` column to an existing transition class as follows:
- Generate and run a migration for adding the column, by running `rails generate statesman:add_most_recent <ParentModel> <TransitionModel>`.
- Backfill the `most_recent` column on old records by running `rake statesman:backfill_most_recent[ParentModel] `.
- Add constraints and indexes to the transition table that make use of the new field, by running `rails g statesman:add_constraints_to_most_recent <ParentModel> <TransitionModel>`.

The upgrade path has been designed to be zero-downtime, even on large tables. As a result, please note that queries will only use the `most_recent` field after the constraints have been added.