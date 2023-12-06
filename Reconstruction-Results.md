# Result Format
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
## CSM
[results.csv](https://github.com/kris701/MARMA/files/13547702/results.csv)

## Precondition Purge
### weak 1/120
[results.csv](https://github.com/kris701/MARMA/files/13538495/results.csv)

## Predicate Greedy
[results.csv](https://github.com/kris701/MARMA/files/13516913/results.csv)


## Old
### CSM
#### Useful
[results.csv](https://github.com/kris701/P9/files/13423640/results.csv)

[csm_useful_results.csv](https://github.com/kris701/P9/files/13402765/csm_useful_results.csv)

[results.csv](https://github.com/kris701/P9/files/13370336/results.csv)


### PDDLSHARP
#### Useful
[pddlsharp_useful_results.csv](https://github.com/kris701/P9/files/13402766/pddlsharp_useful_results.csv)

[results.csv](https://github.com/kris701/P9/files/13374140/results.csv)