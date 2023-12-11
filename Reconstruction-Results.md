# Result Format

## Methods
* `fast_downward`
* `fast_downward_meta`
* `meta_no_cache`
* `meta_hashed`
* `meta_lifted`
* `meta_lifted_iterative`
* `meta_lifted_iterative_no_cache`

## Fields
* **name**: Name of runner
* **domain**: Name of domain
* **problem**: Name of problem
* **solved**: Whether the problem was solved
* **iterative_cache**: Whether iterative caching was turned on
* **memory_used**: Peak amount of memory used (B) both includes both fast downward and reconstruction
* **total_time**: Time used for everything.
* **solution_time**: Translation time + planner time for the first meta plan. Does not include regeneration in the case of invalid meta actions.
* **reconstruction_time**: Time from meta plan is generated to end of program (Does not include init time, which it properly should)
* **cache_init_time**: Time spent reading cache files, often overblown as they are read through an internet connection
* **cache_lookup_time**: Time spent checking cache for replacements
* **planner_time**: Time spent using planner to replace meta actions
* **meta_plan_length**: Length of first meta plan that does not include any invalid meta actions
* **final_plan_length**: Length of plan after reconstruction
* **meta_actions_in_plan**: Number of meta actions in first valid meta plan
* **meta_actions_in_plan_unique**: Number of unique meta actions in first valid meta plan
* **found_in_cache**: The number of replacements found in cache, includes for invalid meta plans
* **added_to_cache**: The number of replacements added to cache, includes for invalid meta plans
* **invalid_meta_actions**: The number of invalid meta actions found, does not include invalid meta actions not used in meta plan
* **invalid_replacements**: (Implementation detail) - How many times the replacement plan is not correct on first attempt
* **legal_operator_count**: The number of applicable instantiations of macro actions, includes those of invalid meta plans. If it is equal to 'meta_actions_in_plan' it means the first applicable instantiation was correct each time. (In the case where everything was found in cache)

# Results
## Precondition Purge
### Weak 1/120
[results.csv](https://github.com/kris701/MARMA/files/13589069/results.csv)

useful
[results.csv](https://github.com/kris701/MARMA/files/13602374/results.csv)

### Weak 5/120
[results.csv](https://github.com/kris701/MARMA/files/13592093/results.csv)

useful
[results.csv](https://github.com/kris701/MARMA/files/13612943/results.csv)

### Weak 15/360
[results.csv](https://github.com/kris701/MARMA/files/13634323/results.csv)

