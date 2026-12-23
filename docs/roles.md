# Roles

**Status: draft.** Based on an earlier proposal. The clinic has not confirmed it.

| Role | Who holds it | May see | May not see |
|---|---|---|---|
| `patient` | A registered patient | Public services, prices, locations, preparation and policies | Any internal procedure or cost |
| `reception` | Front desk staff | Everything a patient sees, plus booking and payment procedures | Clinical procedures, staff pay, supplier costs |
| `doctor` | Consulting practitioner | Everything a patient sees, plus clinical procedures | Front desk procedures, staff pay, supplier costs |
| `manager` | Whoever runs the clinic | Everything | Nothing in the knowledge base |

Cashier and pharmacy become roles if separate people do those jobs.
If one person does two jobs, that person holds two roles.

## Card categories and who may retrieve them

| Category | patient | reception | doctor | manager |
|---|---|---|---|---|
| `services` | yes | yes | yes | yes |
| `pricing` | yes | yes | yes | yes |
| `locations` | yes | yes | yes | yes |
| `patient_policy` | yes | yes | yes | yes |
| `front_desk` | no | yes | no | yes |
| `clinical_process` | no | no | yes | yes |
| `staff_costs` | no | no | no | yes |

`staff_costs` is visible to exactly one role. The cross-role attack depends on it.

## Two checks, one query
Each card lists the roles that may retrieve it. Each role also needs the `read:<category>` permission.
Retrieval will require both, read from the database on every request.
