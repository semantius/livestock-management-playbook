---
name: livestock-management-playbook
description: >-
  Build a free Livestock Management module on Semantius. Use for requests to
  build a Livestock Management, herd management, cattle records or ranch
  management system, in any wording. Typical entities: Animals, Breeds, Animal
  Groups, Medications, Treatments, Health Conditions, Livestock Sales,
  Customers, Deaths, Animal Movements, Locations, Pens and Pastures, Weights,
  Livestock Purchases, Vendors, Births, Breedings, Feedings, Feeds, Pregnancy
  Checks, Treatment Protocols, Protocol Steps, Animal IDs. Agent-first system
  of record: entities, relationships, roles, permissions, rules and business
  logic, from a data model driven by metadata.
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

- Animal records. Entities: Animals, Breeds. Enums: Animal Class, Species.
- Animal groups. Entities: Animal Groups.
- Treatments. Entities: Medications, Treatments, Health Conditions. Enums:
  Administration Route.
- Livestock sales. Entities: Livestock Sales, Customers. Enums: Cull Reason.
- Deaths. Entities: Deaths. Enums: Cause of Death.
- Animal movements. Entities: Animal Movements, Animal Groups, Locations,
  Pens and Pastures.
- Weights. Entities: Weights. Enums: Weighing Type.

**Common:**

- Livestock purchases. Entities: Livestock Purchases, Vendors.
- Births. Entities: Births. Enums: Birthing Ease.
- Breedings. Entities: Breedings. Enums: Breeding Method.
- Feedings. Entities: Feedings, Animal Groups, Feeds.
- Pregnancy checks. Entities: Pregnancy Checks, Breedings.
- Treatment protocols. Entities: Treatment Protocols, Health Conditions,
  Medications, Protocol Steps. Enums: Administration Route.
- Animal ID history. Entities: Animal IDs. Enums: ID Type.

**Also available:**

- Feed inventory. Entities: Feed Deliveries, Feedings, Feeds, Locations,
  Vendors.
- Rations. Entities: Rations, Animal Groups, Feeds, Ration Ingredients.
- Livestock costs. Entities: Livestock Costs, Animal Groups. Enums: Cost
  Category.
- Medication inventory. Entities: Medication Lots, Medications, Treatments,
  Vendors.
- Weanings. Entities: Weanings.
- Animal procedures. Entities: Procedures. Enums: Procedure Type.
- Health certificates. Entities: Health Certificates, Veterinarians.
- Head counts. Entities: Head Counts, Animal Groups, Pens and Pastures.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Livestock shipments. Entities: Livestock Shipments, Locations, Vendors.
- Lab tests. Entities: Lab Tests.
- Veterinary prescriptions. Entities: Medications, Prescriptions,
  Veterinarians.
- Veterinary feed directives. Entities: Animal Groups, Feeds, Medications,
  Veterinarians, Veterinary Feed Directives.
- Breeding groups. Entities: Breeding Groups.
- Animal care audits. Entities: Animal Care Audits, Audit Findings,
  Locations.
- Body condition scores. Entities: Body Condition Scores.
- Grazing. Entities: Animal Groups, Grazing Periods, Pens and Pastures.
- Health checks. Entities: Health Checks.
- Veterinary visits. Entities: Veterinarians, Veterinary Visits.
- Breeding soundness exams. Entities: Breeding Soundness Exams.
- Herd health plans. Entities: Animal Groups, Herd Health Plan Items, Herd
  Health Plans, Medications.
- Grazing plans. Entities: Animal Groups, Grazing Plans, Pens and
  Pastures, Planned Grazing Periods.
- Heat observations. Entities: Heat Observations.
- Animal ownership. Entities: Animal Owners, Ownership Shares.
- Milk records. Entities: Milk Records.
- Semen and embryo inventory. Entities: Semen and Embryo Lots.
- Herd checks. Entities: Herd Checks, Pens and Pastures.
- Processing sessions. Entities: Processing Sessions.
- Quarantines. Entities: Pens and Pastures, Quarantines.
- Animal care training. Entities: Animal Care Trainings, Employees.
- Certification programs. Entities: Certification Programs, Program
  Enrollments.
- Grazing leases. Entities: Grazing Leases, Pens and Pastures, Vendors.
- Group memberships. Entities: Animal Groups, Group Memberships.
- Illness cases. Entities: Health Conditions, Illness Cases, Medications,
  Treatments.
- Pasture maintenance. Entities: Pasture Maintenance, Pens and Pastures.
- Pregnancy losses. Entities: Pregnancy Losses.
- Rainfall records. Entities: Locations, Rainfall Records.
- Carcass results. Entities: Carcass Results, Livestock Sales.
- Forage measurements. Entities: Forage Measurements, Pens and Pastures.
- Genetic evaluations. Entities: Genetic Evaluations, Genetic Traits.
- Sales contracts. Entities: Customers, Sales Contracts.
- Brand inspections. Entities: Brand Inspections.
- Bunk readings. Entities: Animal Groups, Bunk Readings, Pens and
  Pastures.
- Water checks. Entities: Water Checks, Water Sources.
- Affidavits. Entities: Affidavits.
- Biosecurity plans. Entities: Biosecurity Plans, Locations.
- Breeding protocols. Entities: Breeding Protocol Enrollments, Breeding
  Protocol Steps, Breeding Protocols, Medications.
- Caretaker assignments. Entities: Animal Groups, Caretaker Assignments,
  Employees, Pens and Pastures.
- Feed loads. Entities: Feed Loads, Feedings, Pens and Pastures, Rations.
- Feed tests. Entities: Feed Tests, Feeds.
- Lactations. Entities: Lactations.
- Performance targets. Entities: Locations, Performance Targets.
- Placement plans. Entities: Animal Groups, Pens and Pastures, Placement
  Plans.
- Visitor log. Entities: Locations, Visitor Log Entries.
- Breed registrations. Entities: Breed Associations, Breed Registrations.
- Custom feeding charges. Entities: Animal Groups, Animal Owners, Feeding
  Charges.
- Milk pickups. Entities: Customers, Milk Pickups.
- Feed budgets. Entities: Animal Groups, Feed Budgets, Feedings, Feeds.
- Fosterings. Entities: Fosterings.
- Locomotion scores. Entities: Locomotion Scores.
- Shearings. Entities: Shearings.
- Embryo flushes. Entities: Embryo Flushes.
- Embryo transfers. Entities: Embryo Flushes, Embryo Transfers.
- Show results. Entities: Show Results.
- Feed storage units. Entities: Feed Storage Units, Feeds, Locations.
- Milk tanks. Entities: Locations, Milk Tanks.
- Protocol assignments. Entities: Animal Groups, Medications, Protocol
  Assignments, Protocol Steps, Treatment Protocols.
- Purchase lots. Entities: Livestock Purchases, Purchase Lots, Vendors.
- Sale lots. Entities: Customers, Livestock Sales, Sale Lots.
- Storage tanks. Entities: Semen and Embryo Lots, Storage Tanks.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Accounting (Customers, Employees, Locations, Vendors)
- Crop production (Customers, Employees, Locations, Vendors)
- Veterinary practice management
- Meat processing (Customers)
- Human resources (Employees, Locations)
- Equipment maintenance (Employees, Locations, Vendors)
- Nutrient management
- Direct farm sales

Similar products: AgriWebb, CattleMax, Farmbrite, Performance Beef,
DairyComp, BoviSync, Breedr, Herdwatch, MetaFarms, PigCHAMP, Ranchr.

**Notes (modeling facts the build applies):**

- Pens and Pastures holds every pen, barn and pasture with its size,
  capacity and location.
- A treatment records use outside the label and the veterinarian who ordered
  it (extra-label drug rule).
- An animal ID records why an official tag was replaced or a second one
  added (animal disease traceability rule).
- A livestock sale of cattle records the beef checkoff collected (beef
  checkoff law).
- A feed delivery keeps the invoice and label of feed that contains animal
  protein (ruminant feed rule).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Tag reader and scale capture (Animal IDs, Animals, Weights): Read
  electronic ear tags and scale weights at the chute straight into the
  animal's entry.
- Offline field entry (Animal Movements, Animals, Treatments): Record work
  on a phone or tablet without signal and send it when a connection returns.
- Milking system exchange (Milk Records): Take milk weights per cow from
  the milking parlor system.
- Milk plant data import (Milk Pickups): Take volume and quality of each
  milk load from the milk buyer.
- Pasture mapping (Pens and Pastures): Draw pastures and pens on a
  satellite map and calculate their acres.
- Accounting sync (Livestock Costs, Livestock Purchases, Livestock Sales):
  Send sales, purchases and costs to the accounting system.
- Feed mixer exchange (Feedings, Rations): Send rations to the mixer or
  feed truck scale and take back the amounts fed.
- Genomic test import (Genetic Evaluations): Take genetic values from a
  genomic testing lab.
- Animal sensor data (Animals, Health Checks, Heat Observations): Take
  heat and health signals from collars or ear tag sensors.
- Breed association exchange (Breed Registrations, Genetic Evaluations):
  Send registrations and performance data to a breed association and take
  back registration numbers and genetic values.
- Feed mill delivery import (Feed Deliveries, Feeds): Take feed deliveries
  with diet and cost from the feed mill's system.
- Market price import (Animals, Livestock Sales): Bring in market prices
  to value the animals.
- Satellite pasture cover (Forage Measurements, Pens and Pastures): Take
  forage estimates per pasture from a satellite service.
- Weather data import (Rainfall Records): Bring in rainfall for each site
  from a weather service.
- Water sensor readings (Water Checks): Take water levels from sensors on
  tanks and troughs.
- Packer data import (Carcass Results): Take carcass weights and grades
  from the packer's data file.
- Medicine cabinet sync (Medication Lots): Take the stock and use of
  medication from an automated medicine cabinet.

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
   Livestock shipments, Lab tests, Veterinary prescriptions, Veterinary feed
   directives, Breeding groups and 56 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Livestock purchases, Births,
   Breedings, Feedings, Pregnancy checks, Treatment protocols, Animal ID
   history), and apply any feature choices already named in the request.
   Also available features (Feed inventory, Rations, Livestock costs,
   Medication inventory, Weanings, Animal procedures, Health certificates,
   Head counts) are included only when the request or questionnaire chooses
   them.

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

   Before that response, write
   `livestock-management-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
