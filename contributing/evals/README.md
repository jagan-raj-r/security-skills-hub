# Evals

One file per skill: a scenario, what the output must and must not contain, and prompts that should or should not load the skill.

## How to run
1. Run the scenario with the skill installed. Save the output.
2. Run it again with no skill. Save that too.
3. Tick each "Must contain" line for both outputs. The skill should pass more of them and keep the same report structure.
4. Check that the Summary counts match the rows in the table.
5. Repeat the skill run 3 times. The structure should not change between runs.
6. Paste each "Should trigger" and "Should not trigger" prompt into a fresh session and check which skill loads.

Run the checks on the model you use in production, and on a smaller model as well.
