---
name: livestock-management-playbook
description: >-
  Build a free Livestock Management module on Semantius. Use for requests to
  build a Livestock Management, herd management, cattle records or ranch
  management system, in any wording. Typical entities: Animal Group, Medicine,
  Treatment, Health Condition, Death Record, Animal Movement, Location,
  Pasture or Pen, Animal, Breed, Weight Record, Livestock Sale, Livestock Sale
  Line, Company, Birth, Feed, Feeding Record, Breeding Event, Livestock
  Purchase, Animal Identifier. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# Livestock Management Playbook

Build a Livestock Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Herds and groups. Entities: Animal Group. Enums: Species.
- Treatments and vaccinations. Entities: Medicine, Treatment, Health
  Condition.
- Deaths and disposal. Entities: Death Record. Enums: Cause of Death,
  Disposal Method.
- Pens, pastures and animal moves. Entities: Animal Movement, Location,
  Animal Group, Pasture or Pen.

**Common:**

- Animal records. Entities: Animal, Breed. Enums: Animal Class, Species.
- Weights and growth. Entities: Weight Record.
- Livestock sales. Entities: Livestock Sale, Livestock Sale Line, Company.
- Births. Entities: Birth, Animal.
- Feeding records. Entities: Feed, Feeding Record, Animal Group.
- Breeding records. Entities: Breeding Event, Animal.
- Livestock purchases. Entities: Livestock Purchase, Company.
- Tags and official IDs. Entities: Animal Identifier, Animal. Enums:
  Identifier Type.

**Also available:**

- Pregnancy checks. Entities: Pregnancy Check, Animal, Breeding Event.
- Group membership history. Entities: Group Membership, Animal, Animal
  Group.
- Rations. Entities: Ration, Ration Ingredient, Animal Group, Feed. Enums:
  Animal Class.
- Treatment protocols. Entities: Treatment Protocol, Treatment Protocol
  Step, Health Condition, Medicine, Treatment.
- Livestock costs. Entities: Livestock Cost, Animal Group. Enums: Livestock
  Cost Category.
- Weaning. Entities: Weaning Record, Animal.
- Head counts. Entities: Head Count, Animal Group.
- Feed stock. Entities: Feed Delivery, Company, Feed, Feeding Record,
  Location.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Headcounts for untagged groups. Entities: Animal Group, Headcount
  Change.
- Castration and other procedures. Entities: Animal Procedure.
- Handling sessions. Entities: Animal Group, Handling Session, Medicine,
  Treatment, Weight Record.
- Illness cases. Entities: Health Case, Health Condition, Medicine,
  Treatment.
- Medicine stock. Entities: Company, Medicine, Medicine Batch, Treatment.
- Livestock shipments. Entities: Company, Livestock Shipment, Location.
- Daily livestock checks. Entities: Livestock Check, Pasture or Pen.
- Health certificates and permits. Entities: Location, Movement Document,
  Veterinarian.
- Heat detection. Entities: Heat Observation.
- Lab tests. Entities: Lab Test, Veterinarian.
- Body condition and other scores. Entities: Animal Score.
- Bunk readings. Entities: Bunk Reading, Pasture or Pen.
- Feed stock counts. Entities: Feed, Feed Delivery, Feed Stock Count,
  Feeding Record, Location.
- Carcass results. Entities: Carcass Result, Company, Livestock Sale.
- Lactation tracking. Entities: Lactation, Milk Record.
- Milk production. Entities: Milk Record.
- Performance targets. Entities: Performance Target.
- Prescriptions and feed directives. Entities: Medicine, Treatment,
  Veterinarian, Veterinary Prescription.
- Purchase lines. Entities: Company, Livestock Purchase, Livestock
  Purchase Line.
- Animal care audits. Entities: Animal Care Audit, Audit Finding,
  Location.
- Quality and marketing programs. Entities: Livestock Program, Program
  Enrollment.
- Genetic evaluations. Entities: Animal, Genetic Evaluation.
- Semen and embryo stock. Entities: Breeding Event, Semen and Embryo Lot.
- Animal ownership shares. Entities: Company, Ownership Share.
- Breeding seasons. Entities: Animal Group, Breeding Event, Breeding
  Season.
- Feed bins. Entities: Feed, Feed Delivery, Feed Storage, Feeding Record,
  Location.
- Feed budgets. Entities: Animal Group, Feed, Feed Budget, Feeding Record.
- Feed orders. Entities: Company, Feed, Feed Delivery, Feed Order,
  Location.
- Medicine stock corrections. Entities: Medicine, Medicine Batch, Medicine
  Stock Change.
- Quarantine. Entities: Pasture or Pen, Quarantine.
- Veterinary visits. Entities: Veterinarian, Veterinary Visit.
- Billing for custom feeding. Entities: Company, Feeding Invoice, Feeding
  Invoice Line, Livestock Cost, Ownership Share.
- Breeding soundness exams. Entities: Breeding Soundness Exam.
- Grazing plans. Entities: Animal Group, Grazing Plan, Pasture or Pen.
- Livestock sale contracts. Entities: Company, Livestock Sale, Livestock
  Sale Contract.
- Fostering. Entities: Fostering Record.
- Pasture checks. Entities: Pasture Assessment, Pasture or Pen.
- Breed registrations. Entities: Animal, Breed, Breed Registration.
- Visitor log. Entities: Farm Visit, Location.
- Rainfall records. Entities: Location, Rainfall Record.
- Water point checks. Entities: Water Level Reading, Water Point.
- Wool, egg and other yields. Entities: Yield Record.
- Embryo flushes. Entities: Embryo Flush.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Company, Location)
- Crop Management (Company, Location)
- Equipment Maintenance (Company, Location)
- Manure and Nutrient Management (Location)
- Meat Processing
- Veterinary Practice Management
- Farm Product Sales
- Commodity Risk Management
- Human Resources (Location)

Similar products: AgriWebb, CattleMax, Farmbrite, Performance Beef,
DairyComp, Herdwatch, MetaFarms, PigCHAMP, Breedr.

**Notes (modeling facts the build applies):**

- Location is the site: each Pasture or Pen belongs to one Location, and an
  Animal Movement names the Location and the Pasture or Pen it goes from and
  to.
- Animal Identifier records whether an official tag can be read
  electronically, and the place and reason when it is replaced (animal
  disease traceability).
- Treatment records an extra-label use and who ordered it (extra-label drug
  use rule).
- Feed Delivery keeps the invoice and the label of feed that contains animal
  protein (ruminant feed ban).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `livestock-management` ("Livestock Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Headcounts for untagged groups, Castration and other procedures, Handling
   sessions, Illness cases, Medicine stock and 38 more. Just ask if you want
   to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Animal records, Weights and
   growth, Livestock sales, Births, Feeding records, Breeding records,
   Livestock purchases, Tags and official IDs), and apply any feature
   choices already named in the request. Also available features (Pregnancy
   checks, Group membership history, Rations, Treatment protocols, Livestock
   costs, Weaning, Head counts, Feed stock) are included only when the
   request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Livestock Management" with slug `livestock-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
