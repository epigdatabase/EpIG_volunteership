# Literature as an occurrence source — rules (DRAFT)

Front: `epig-literatura` (SDM coordination) · Status: **draft v0.2, 2026-11-26. v0.1 approved as base by MJCH; v0.2 not yet approved. No commit until 2026-12-18.** · Owner: MJCH

Scope: literature records feeding the Neotropical epiphyte occurrence database of MS1 (MJCH's database; not EpIG-DB 2.0).
Applies to the frozen versions `literature_2021` and `literature_2024`, and to every new batch (`literature_2026`, …).

Nothing in this document is applied yet. Work on the data starts on 2026-12-18 (after the MS2 submission).
`EpIG_2_0_mngmt` is never edited from this front: this front produces proposal files; the EpIG management session applies them after MJCH approves counts/diffs.

---

## 1. Source of the data and what the backbone percentage means

- Primary source: Google Sheet **"Projeto México"** (Flavio Ramos). Relevant tabs:
  - 2021 batch: Amazônia, Cerrado, Pantanal+Caatinga, Neotrópico.
  - `Species list Neotropics2024` (includes column **"Forma de vida"** = habit as given by the author).
  - `NeotropicsPapers/Data2022-2026` (Juana, task A.4).
  - Templates (`TemplateData`) and `Metadata`.
- Literature species lists were copied **in full**, without filtering to epiphytes. `TemplateData` has no habit column. The EpiList filter of 2021 was applied to herbarium sources only.
- The supplementary-material database (10,363 records; Carmona-Higuita 2023, SM1/Table S2) is Projeto México **after** EpiList filtering. The current `literature_2021` (26,003 records; 25,606 without the 397 previously excluded) is the unfiltered reconstruction.
- Consequence: the **percentage of an article's records whose name matches the backbone** (`pct_backbone`) measures how much of the article is about epiphytes, and is a valid signal for the article class.

Definition (decided 2026-11-26): `pct_backbone = 1 − n_active_records_out_backbone / n_active_records`, computed per article after merging split articles (§5).
- **Active records** are records not already flagged as excluded. Previously excluded records are left out of both the numerator and the denominator.
- It is computed in memory from processing and is not stored as a column in the data.

## 2. Article class: two independent signals

The article is the unit of decision.

### Signal 1 — backbone percentage (rule-based)

| Condition | Result |
|---|---|
| `n_active_records ≥ 10` and `pct_backbone ≥ 0.80` | (a) |
| `n_active_records ≥ 10` and `pct_backbone < 0.80` | (b) or (c), depending on the article's scope (whole flora vs one taxonomic group) |
| `n_active_records < 10` | no signal-1 class; decided by title or manually |

### Signal 2 — automatic classification from title + abstract

1. Look up the article in OpenAlex by title (plus year and first author to disambiguate). Store `doi`, `openalex_id`, `abstract_available`.
2. Claude classifies the title and abstract into (a), (b) or (c) and writes a one-sentence justification (`class_llm`, `class_llm_reason`).
3. Pilot by the coordination: 19 of 20 articles were found in OpenAlex with a DOI and 16 had an abstract. Classes were clear except for mixed-habit groups.

### Reconciliation

| Situation | Outcome |
|---|---|
| Signal 1 and signal 2 agree | accepted (`class_basis = "pct+llm"`) |
| They disagree, there is no abstract, or `n_records < 10` | manual review queue (volunteers or MJCH), `class_basis = "manual"` |

For `n_records < 10`, a title-only automatic class may be accepted when signal 2 is unambiguous. Everything else goes to manual review.

## 3. Classes

- **(a) epiphyte study.** The article is about epiphytes: inventories, ecology, phorophytes, networks, or new records of epiphytes. A flora of a taxonomic group with ≥ 80 % of records in the backbone is also (a).
- **(b) general flora or checklist.** All life forms of a site or region.
- **(c) taxonomic group with mixed habits.** A flora, checklist or study of one group with epiphytic and non-epiphytic members: ferns and lycophytes, Araceae, Orchidaceae, Bromeliaceae, Piperaceae, Cactaceae, Gesneriaceae, … Only applies when it falls below the 80 % threshold.

## 4. Decision for each out-of-backbone name

This step applies only to names with no backbone match. Rules are evaluated **in this order**; the first rule that applies wins.

| # | Condition | Decision | `exclusion_reason` |
|---|---|---|---|
| 1 | Family in the mistletoe/parasite list (§4.2) | exclude | `parasite (mistletoe)` |
| 2 | The author marks it as epiphyte or hemiepiphyte (e.g. `Forma de vida` in Neotropics2024, or the habit stated in the article). **Applies to all classes, (a), (b) and (c)**: the observer saw the plant on a tree | → Gerhard | — |
| 3 | Class (a), family in the closed tree list (§4.1), and the genus has **no** epiphytes in the backbone | exclude | `phorophyte recorded as species` |
| 4 | Class (a), any other case (including mixed families and accidental epiphytes) | → Gerhard | — |
| 5 | Class (c), and the genus has epiphytes in the backbone | → Gerhard | — |
| 6 | Class (c), any other case | exclude | `non-epiphyte in mixed-habit group` |
| 7 | Class (b), any other case | exclude | `non-epiphyte in general flora` |

Notes:
- **Accidental epiphytes are never excluded.** They go to Gerhard, as in the other sources.
- These families always go to Gerhard in (a) and (c) and are never treated as phorophytes: Moraceae, Clusiaceae, Araliaceae, Urticaceae, Melastomataceae, Griseliniaceae. The same applies to every family that has epiphytes in the backbone: Ericaceae, Rubiaceae, Solanaceae, Gesneriaceae, Marcgraviaceae, Cactaceae, Piperaceae, Begoniaceae, Campanulaceae, Onagraceae, Crassulaceae, Asteraceae, Cyclanthaceae, Hydrangeaceae, Schlegeliaceae, Lentibulariaceae, …
- Rule 2 in (b) was decided on 2026-11-26: a general flora whose author marks the name as epiphyte sends that name to Gerhard instead of excluding it.
- Names sent to Gerhard are grouped **by article**, with the article's DOI, class and the author's habit, if any.

### 4.1 Closed list of tree families — phorophytes

**The backbone decides the list (decided 2026-11-26).** A family enters the list only if it has **no** epiphyte and **no** hemiepiphyte in the backbone. The genus guard of rule 3 stays: if the genus has any epiphyte in the backbone, the name goes to Gerhard anyway. EpIG management runs the check (today if time allows, otherwise on 2026-12-18), and the list is frozen with the backbone version it was checked against.

Candidate list to be checked. These are woody families with no known Neotropical epiphytes or hemiepiphytes:

```
Anacardiaceae, Annonaceae, Arecaceae, Bixaceae, Boraginaceae*, Burseraceae,
Calophyllaceae*, Caryocaraceae, Chrysobalanaceae, Combretaceae, Elaeocarpaceae,
Euphorbiaceae, Fabaceae, Fagaceae, Humiriaceae, Juglandaceae, Lauraceae,
Lecythidaceae, Malvaceae, Meliaceae, Myristicaceae, Myrtaceae, Nothofagaceae,
Pinaceae, Podocarpaceae, Rutaceae, Salicaceae, Sapindaceae, Sapotaceae,
Simaroubaceae, Vochysiaceae
```

\* Flagged for special attention in the backbone check. Families left out of the candidates until the check: Cunoniaceae (*Weinmannia* is reported as a hemiepiphyte), Primulaceae, Bignoniaceae, Chloranthaceae, Aquifoliaceae, Dilleniaceae.

### 4.2 Mistletoe/parasite list

```
Loranthaceae, Santalaceae (incl. former Viscaceae and Eremolepidaceae), Viscaceae,
Misodendraceae, Apodanthaceae; genus Cuscuta (Convolvulaceae)
```

## 5. Pre-processing (before any classification)

1. **Encoding.** Repair mojibake in titles, authors and localities: `EPAFITAS → EPÍFITAS`, `ORQUADEAS → ORQUÍDEAS`, `a" → –`, `AAfO → ÇÃO`, … Use a mapping table plus `ftfy`. Keep the raw string in `title_raw`.
2. **Split articles.** Rows of the same article are merged by giving them **one shared `article_id`**. The rows themselves are kept (§8). Match rows that are the same article by: same normalized first author and year, plus normalized title prefix (ASCII, lowercase, letters only, first 35 characters), plus manual confirmation. At least 12 cases exist (e.g. Anjos-Silva 2000, Arévalo & Betancur 2004, Benavides et al. 2011). Write a mapping table `row_id → article_id` and never drop rows silently.
3. **Missing keys.** Articles without a year or with an ambiguous source key (e.g. "Rodriguez") get one from the DOI/OpenAlex record, or from manual review.

## 6. Step by step — `literature_2021` and `literature_2024`

| Step | Action | Output (proposal file, this front) |
|---|---|---|
| 0 | EpIG management delivers three things: (i) the tree-family list checked against the backbone (§4.1); (ii) a name-level table (article, name, family, genus, author habit); (iii) whether `literature_2021` has a unique id per reference (P9) | inputs |
| 1 | Read the frozen versions (read-only) and the round-3 table `output/review/literature_round3_by_article_*.csv` | — |
| 2 | Pre-processing (§5) | `literature_article_register.csv`, `article_merge_map.csv` |
| 3 | Signal 1 (§2) | `class_pct` column |
| 4 | OpenAlex lookup and signal 2 | `doi`, `openalex_id`, `abstract_available`, `class_llm`, `class_llm_reason` |
| 5 | Reconciliation; build the manual queue | `class_final`, `class_basis`, `manual_review_queue.csv` |
| 6 | Manual review (volunteers/MJCH) | `review_status`, `reviewer` |
| 7 | Name-level decisions (§4). Needs a name-level table (article, name, family, genus, author habit) from EpIG management | `literature_name_decisions.csv` (name, article_id, decision, exclusion_reason, rule_no) |
| 8 | Summary for MJCH: counts per class, per rule and per reason; diff against the current round-3 list. Official counts come from the review chunks of `01b_taxonomy_wcvp.Rmd` (`review_lists`, `review_round3`) | `literature_rules_summary_<date>.md` |
| 9 | After MJCH's OK: hand the files to the EpIG management session, which applies them in `EpIG_2_0_mngmt` as flags and reasons (§8) | — |
| 10 | Gerhard list grouped by article | `gerhard_literature_round3_<date>.csv` |

## 7. New batches (`literature_2026`, …)

1. **Search.** Use the SM1 keywords and combinations (`epiphyt*` AND inventory/diversity/species richness/composition/flora; plus vegetation, flora, orchid, bromeli\*, fern) and inclusion criteria 1–8. Record the databases used and the search date (O4).
2. **Inclusion.** Only references with a species list and some locality information.
3. **Intake template.** Use `TemplateData` plus new columns `habit_author` (the habit as stated by the author) and `doi` (proposal).
4. **Article register at intake.** Fill `article_id`, DOI, type (journal article, thesis, book chapter, flora, checklist…), class (§2–3) and `review_status` (`extracted → classified → reviewed → frozen`).
5. **Darwin Core mapping.**
   - Occurrence and taxon: `occurrenceID`, `basisOfRecord = MaterialCitation`, `scientificName`, `verbatimIdentification`.
   - Location: `country`, `stateProvince`, `county`, `locality`, `decimalLatitude`, `decimalLongitude`, `coordinateUncertaintyInMeters`, `georeferenceSources`, `georeferenceProtocol`.
   - Event: `eventDate`/`year`, `recordedBy`, `habitat`.
   - Reference: `associatedReferences`/`bibliographicCitation`.
   - Non-DwC columns as in the 2023 supplementary material: `database_id`, `source`, `prev*`, `references`, `article_id`, `habit_author`.
   - Records without coordinates are kept (they count in MS1). The minimum locality level is open (O5).
6. **Classification and name decisions.** Same as §2–4, through the steps of §6.
7. **Freeze.** Each batch becomes a version `literature_<YYYY>` with a manifest:
   - date and batch author
   - search window
   - number of articles and records
   - backbone version
   - version of these rules
   - checksum

   A frozen version is never edited. Corrections go to the next version or to a change log.

### Batch register

| Batch | Made by | Criteria | Scope assigned | Scope done | Notes |
|---|---|---|---|---|---|
| `literature_2021` | MJCH | SM1 | Neotropics, 1920–2021, search 2021-03-03 to 2021-11-16 | 700 references (694 rows today, before merging split articles) | Processed with Claude Code; reconstructed from Projeto México (10,766 previous + 15,237 added records; 397 previously excluded) |
| `literature_2024` | Jaén Carvajal | SM1 | publications 2021–2025 | **only 2024 articles, probably incomplete** (22 articles) | Source: e-mail "Apoyo en proyecto EpIG", Oct 2024; tab `Species list Neotropics2024` |
| `literature_2026` (planned) | Juana (ClickUp 124f7bm9v5g, A.4) | SM1 | publications 2022–2026, plus what is missing from 2024 | — | — |

### Reviewing a volunteer's delivery (e.g. Juana, A.4)

Checklist:
- template columns complete
- one row per record
- a DOI or full citation per article
- the author's habit filled in when the article gives it
- encoding clean
- country and locality present
- SM1 criteria met
- **Deduplication against `literature_2024`:** every article checked against 2024 by DOI or the normalized key (first author + year + title prefix, §5). Duplicates are flagged, not re-entered.
- **Completing 2024:** 2024 articles that `literature_2024` missed are added, and marked as completing the 2024 batch.
- **Deduplication against `literature_2021`:** same check as for 2024.

## 8. Data handling

- **Rows are never deleted (decided 2026-11-26).**
  - `raw` and `processing` always have the same number of rows.
  - Every decision of this front (article class, exclusion, sent to Gerhard, merge of split articles) enters processing as a flag or reason column, and is logged in `changes`.
  - Counts come from the review chunks of `01b_taxonomy_wcvp.Rmd` (`review_lists`, `review_round3`), which read processing and never write it.
  - Quantities used only for decisions (e.g. `pct_backbone`) are computed in memory.
- Files with exact coordinates never go to git. Put them in a git-ignored folder or outside the repo.
- The Peperomia lot is confidential. Do not copy it into proposal files shared outside the front.
- No commit, push, e-mail or change in ClickUp beyond comments in this front's tasks without MJCH's OK.

## 9. Open items

Decided on 2026-11-26:
- O1: `pct_backbone` uses active records only.
- O2: rule 2 applies to all classes.
- O3: the backbone decides the tree-family list.

Delivered by EpIG management on 2026-11-26 (step 0), in `EpIG_2_0_mngmt/output/review/`. Verified read-only by this front on 2026-11-26 after MJCH's pull.

**Name-level table:** `literature_round3_names_by_article_2026-11-26.csv`, 16 columns.
- **Verified:** 28,807 article × name rows: 24,705 from `literature_2021` and 4,102 from `literature_2024`. Records sum to 26,003 + 4,330. There are no coordinate columns.
- Key columns: `name_wcvp`, `verbatim_names`, `family`, `genus`, `taxonRank`, `lifeForm_author`, `in_backbone`, `genus_in_backbone`, `family_species_in_backbone`, `n_records`, `n_records_excluded`.
- `in_backbone`: yes 20,885 · no 4,250 · "genus level / no code" 3,672. The last group is mostly genus-rank names; there are also some variety, subspecies and family ranks. Note for later: how to treat names above species rank (P12).

**Families not in the backbone:** `literature_families_not_in_backbone_2026-11-26.csv`.
- **Verified:** 135 families with no species in the backbone, 947 names, 981 records. Poaceae has 239 names.

**Backbone species per family in the tree candidates (§4.1).** These are the values of `family_species_in_backbone`.
- 0 species: Anacardiaceae, Annonaceae, Boraginaceae, Chloranthaceae, Chrysobalanaceae, Combretaceae, Dilleniaceae, Euphorbiaceae, Fagaceae, Juglandaceae, Lauraceae, Lecythidaceae, Myristicaceae, Podocarpaceae, Salicaceae, Sapotaceae, Simaroubaceae, Vochysiaceae.
- 1 or more species: Arecaceae 1, Burseraceae 2, Calophyllaceae 8, Elaeocarpaceae 3, **Fabaceae 2**, Malvaceae 5, Meliaceae 2, Myrtaceae 4, Rutaceae 1, Sapindaceae 1. Among the families left out: Aquifoliaceae 3, Bignoniaceae 2, Cunoniaceae 2, Primulaceae 8.
- No literature name, so no value: Bixaceae, Caryocaraceae, Humiriaceae, Nothofagaceae, Pinaceae. **Confirmed by EpIG management: 0.** They have no row in the backbone (accepted, morphospecies or unplaced).
- **Rubiaceae confirmed: 211 species** in the backbone. The column was right and the earlier "1–2" in EpIG management's summary was wrong.
- **Fabaceae: 2 species**, *Chamaecrista longipes* and *Senegalia macbridei*.
- Basis of these counts: accepted and included species. The backbone has 103 families and 31,289 species counted this way.
- **Families with only 1–2 species in the backbone:** 40 in total. The full list is available from EpIG management on request.
  - Mostly trees or woody, as classified by EpIG management by eye: Fabaceae 2, Arecaceae 1, Bignoniaceae 2, Burseraceae 2, Cunoniaceae 2, Meliaceae 2, Paulowniaceae 2, Rutaceae 1, Sapindaceae 1, Celastraceae 1, Cannabaceae 1, Verbenaceae 1, Loganiaceae 1, Zamiaceae 2.
  - The other 26 are herbs, ferns or climbers, e.g. Alismataceae, Apiaceae, Cyperaceae, Juncaceae, Gleicheniaceae, Passifloraceae.
  - Full list, with species, source and a tree flag: `output/review/literature_backbone_families_1_2_species_2026-11-26.csv` (EpIG management, uncommitted). **Verified by this front on 2026-11-26:** 40 families, 52 species and 105,868 records in the base. Columns: `family`, `species_in_backbone`, `species`, `sources`, `n_records`, `usual_habit_of_the_family_not_verified`, `trees_in_the_family_not_verified`. 19 families are flagged `yes` for trees. Zamiaceae is flagged `no`, although EpIG management's earlier message listed it among the woody families. **Discrepancy:** EpIG management's message gives source NSPP for *Bursera simaruba*, but the file's `sources` for Burseraceae reads `(empty) | GZP`, and NSPP appears nowhere in the file. To be confirmed by EpIG management. The habit given per family is EpIG management's general knowledge and is not verified; someone on the team should confirm the closed tree list.
  - Woody families of the 40 not named in EpIG management's earlier message: Alzateaceae (*Alzatea verticillata*), Paracryphiaceae (*Quintinia*), Phyllonomaceae (*Phyllonoma tenuidens*), Petiveriaceae (*Seguieria americana*), Schoepfiaceae (*Schoepfia flexuosa*, root parasite), Grossulariaceae (*Ribes*), Lamiaceae 1 (*Callicarpa flavida*).
- **Questionable backbone entries (finding by EpIG management, for Glenda and the backbone front).** Some of these 1–2 species are common trees or herbs that are in the backbone, e.g. *Bursera simaruba*, which has 102,017 records in the base, source NSPP. Others: *Guarea kunthiana*, *Trichilia moschata*, *Monotagma laxum*, *Alzatea verticillata*. Records of these names match the backbone, so they are counted as "in backbone" and never reach round 3.
  - Effect on literature, checked by this front on the name-level table: small. Seven of these species appear in literature, in 10 rows, 12 records and 8 articles: *Alzatea verticillata* 3, *Phyllonoma tenuidens* 3, *Monotagma laxum* 2, *Bursera simaruba* 1, *Drymaria cordata* 1, *Geranium chilloense* 1, *Guarea kunthiana* 1.
  - Implication: such names slightly inflate `pct_backbone`, and rule 3 cannot catch them, because rule 3 only sees out-of-backbone names. Not decided; it depends on the backbone front marking habits.
- Implication, not a decision: under the rule "a family enters the list only if it has no epiphyte in the backbone", Fabaceae and the other families with 1 or more species drop out of the family list. Rule 3 then has to rely on the genus (`genus_in_backbone = FALSE`), as EpIG management noted. How to word rule 3 is open until the list is frozen.

**P9:**
- `literature_2021` has no article id. The link is by text, `associatedReferences` + `bibliographicCitation`.
- **Verified:** 694 distinct pairs in 2021 (716 with 2024).
- An `article_id` is to be created as described in §5.

**Author's habit (`lifeForm_author`).**
- **Verified:** only `literature_2024` has it: 813 records in 674 name rows (reported: 811). `literature_2021` has none, so rule 2 can only fire on 2024 data and new batches.
- The field is a compound string with one count per habit. One example is "holoepiphyte [E] 46 | tree [Treelet] 24 | nomadic vine [NV] 21". So the same name can carry several habits, and it has to be parsed before rule 2 is applied.
- Parsed sums (777) are close to the reported figures but not identical, because the basis differs: herb 225, holoepiphyte 162, shrub 107, tree 92, terrestrial (habit not given) 83, nomadic vine 34, aquatic 25, lithophyte 21, fern 13, hemiepiphyte 11, parasite 2, climber 2.
- 512 out-of-backbone rows have an author habit.
- For later: whether nomadic vine and hemiepiphyte count as "marked as epiphyte" for rule 2, and how lithophyte, parasite and multi-habit names are handled (see O6).

**Change in the round-3 review table (EpIG management, 2026-11-26; `review_round3` chunk of `scripts/01b_taxonomy_wcvp.Rmd`; reported, not committed).**
- Doubtful names that do match the backbone now enter the table too, not only names outside it.
- New column `case`, with five values: `not in the backbone` (code 0), `fuzzy match` (2f), `WFO synonym kept` (2w), `epiphyte of the old EpIG-DB` (2e), `homonym to review` (rev).
- New column `matched_backbone_name`: for the doubtful cases, the backbone name assigned to the record.
- One row per dataset, case and species.
- Files renamed: `round3_not_in_backbone_by_dataset.csv` → `round3_names_by_dataset.csv`, and `round3_not_in_backbone_species.csv` → `round3_names_species.csv`.
- Implication for this front, to settle after 2026-12-17: §4 applies to `case = "not in the backbone"`. Whether the article class and the exclusion reasons also apply to the four doubtful cases in literature is not decided. For now they go to Gerhard as in the other datasets. Counts in §6 step 8 must read the renamed files.

Deferred until after 2026-12-17:
- **O4 / P10:** search databases for SM1 and new batches.
- **O5 / P5:** minimum locality level for records without coordinates.
- **P4:** origin and uncertainty of the 2021 coordinates.
- **P8:** meaning of SM1 criterion 8 ("herbarium records").
- **P11:** Brazilian Atlantic Forest in new batches; whether Juana uses the SM1 keywords and criteria.
- **P12:** species-level-only rule in MS1.
- **P13:** provenance of the Peperomia lot.
- **O6:** what to do with an out-of-backbone name that the author marks as herb, shrub, tree or terrestrial. Examples: exclude with a reason such as `non-epiphyte per author`; or let the article class decide; or let it override rule 4 in (a). No decision yet.

## Change log

- v0.1 (2026-11-26): first draft. MJCH approved it as base.
- v0.2 (2026-11-26):
  - O1: `pct_backbone` uses active records only.
  - Rule 2 applies to all classes.
  - The backbone decides the tree-family list.
  - New §8 rule: no row deletion; decisions as flags logged in `changes`; counts from the review chunks of `01b_taxonomy_wcvp.Rmd`.
  - New batch register.
  - Checklist for Juana: deduplicate against 2024 and complete the missing 2024 articles.
  - Later the same day, §9: EpIG management's step-0 deliveries recorded (name-level table, families not in backbone, P9 answered, author-habit counts); new open item O6.
  - Later the same day, §9: step-0 figures verified on the files. Discrepancies noted: Rubiaceae has 211 backbone species; author habit covers 813 records and is a compound field. Backbone species counts for the tree candidates recorded.
  - Later the same day, §9: EpIG management confirmed Rubiaceae 211 and Fabaceae 2, and listed the woody families with 1–2 backbone species. The five unchecked families have 0. The change to the round-3 table (`case`, `matched_backbone_name`, renamed files) is recorded. Also recorded: the full list of the 40 families with 1–2 backbone species, and the questionable backbone entries (*Bursera simaruba* etc.) with their small effect on literature (12 records).
