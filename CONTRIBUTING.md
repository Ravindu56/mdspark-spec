# Changing the spec

1. **Spec first.** Change the requirement here before, or together with, the code. Link the
   two pull requests.
2. **IDs are permanent.** Never renumber or reuse one. Mark a dropped requirement `Withdrawn`
   and keep the row.
3. **One testable statement per requirement.** Use "must", "should" or "may". Say what must be
   true, and leave how to the code unless the method is itself the requirement.
4. **Status needs evidence.** Do not mark a requirement `Implemented` without naming code, a
   test or a recorded result. If any part is missing, use `Partial` and link a gap.
5. **Contracts are strict.** Any change to a flag, message field or output column updates
   `contracts/` in the same change and says whether it is breaking.
6. **Do not copy measured numbers by hand.** Link the generated result file. A number quoted
   to explain a gap must state how it was obtained.
7. **Update the baseline.** When the spec is checked against newer code, change the baseline
   commit in `README.md` and recheck every `Partial` and `Planned` row.

Objectives O1 and O2 are set by the supervisor and change only with their agreement.

Use [templates/feature.md](templates/feature.md) for a new feature area. Versions follow
semantic versioning: major for a breaking contract change, minor for new requirements, patch
for corrections.
