# Pathogen Map
### Interactive encyclopedia of infectious pathogens and their antimicrobials

A bedside and teaching tool by Warodom Phaenthong, M.D. It is one self-contained HTML page
(`pathogen-map.html`, opened by `index.html`) that runs in the browser, with no installation and no data
sent anywhere. Version 1.2.3.

It is decision support for healthcare professionals. It does not replace the source documents, your local
antibiogram, hospital protocols, renal function and allergy checks, or clinical judgement.

**Open it:** https://sirmarkthemighty-ctrl.github.io/Pathogen_Map/

## What it does

- **342 pathogens** plus infection-site (empirical therapy) cards, in two views: **Notes** (handwritten-style
  outline, the default) and **Map** (mind map; drag to pan, pinch or scroll to zoom).
- **Grouped for learning:** Gram-positive, Gram-negative and other bacteria, fungi, protozoa, parasites, viruses
  and prions, with sub-groups largely following Murray's *Medical Microbiology* (9th ed); species of one genus sit
  under one node.
- **Table view** (Map | Notes | Table): organism, group, first-line, alternative, avoid and source in one scrolling table that follows the search and filters.
- **Detail box** (right-click or long-press): key points, first-line, alternative and avoid drugs, endemic area,
  vector, screening and diagnostic tests, and **source buttons** (IDAT, CDC Yellow Book, handbook page, or
  "general knowledge"). Only key points and first-line open by default; "Show all details" opens the rest.
  Print one organism on a page.
- **Filters** (persistent box under the toolbar; one row per group, every group folds and shows what is chosen, a bar of removable chips lists the active filters, and every chip shows how many organisms it gives and greys out at zero): pathogenicity, community or hospital acquired, type, vector
  (mosquito, tick, mite, flea, louse, sandfly, tsetse fly, blackfly, triatomine bug, deer fly), Gram stain, endemic
  area and tropical, and source (Thai guideline, international source, handbook, handbook only, no regimen listed). Search, Saved and Recent lists, first-line drug beside each name and the "Show related (grey)" setting (both on by default) that shows the neighbouring organisms and groups of a search match in grey, for comparing. On phones the detail sheet has a drag handle (drag up for a taller sheet) and a Plain font option makes the Notes view easier to read.
- **Tools:** drug-first view grouped by class, empirical helper, clinical clues, compare up to three.
- Thai or English interface, light and dark themes, a **Key** button explaining the colours, keyboard access.

## Sources and what is not covered

Drug lists follow the Siriraj *Handbook of Infectious Disease* (Faculty of Medicine Siriraj Hospital, Mahidol
University), with the more recent guidance used as the main source where it differs:

- **Thai guidelines used as the main source where available:** Thai Transplant Care 2025 (BK polyomavirus), the Thai COVID-19 guideline of 12 Aug 2024, the Thailand H. pylori consensus 2015, the Thai DDC rabies guide (2019) and the Thai UTI guideline 2568 (IDAT).
- **IDAT 2026** (Infectious Disease Association of Thailand): Guidance for the Treatment of Multidrug-Resistant
  Gram-Negative Bacterial Infections (AmpC, ESBL, CRE, Acinetobacter, Pseudomonas, Stenotrophomonas) and the
  melioidosis guideline, with the Thai DDC Melioidosis Manual 2021.
- **CDC and WHO** clinical pages and guidelines, for example anthrax (CDC 2023), tetanus, botulism (CDC 2021, with the Ramathibodi Poison Center antitoxin protocol), plague, tularemia, diphtheria, pertussis, yellow fever, Ebola, Lassa, CCHF, MERS, Nipah, polio, HTLV-1, prion diseases, and several protozoa and worms; the **CDC Yellow Book 2026** for the endemic areas of 18 organisms.
- **IDSA / ATS guidelines:** blastomycosis (2008), coccidioidomycosis (2016), nontuberculous mycobacteria (2020) and the 2022 consensus on less common NTM.
- **Mandell, Douglas and Bennett's *Principles and Practice of Infectious Diseases*, 9th ed (2020):** the source for rare yeasts and bacteria (Trichosporon, *Malassezia*, *Streptomyces* and other *Bacillus* species), and a cross-check for about 80 existing entries; where it adds a dose or a different first-line drug, the entry shows both and says which is which. Other references: ESC 2023 endocarditis guideline, IDSA catheter-infection guideline 2009, ATS/IDSA NTM statement 2007, UKHSA, and the MSD Manual for a few rare organisms.
- **Added in 1.1.0:** BK polyomavirus (also Reidy et al., *J Clin Med* 2025, on the 2024 international consensus),
  human herpesviruses 6–8 (Mandell; NIH HIV guideline) and HPV type groups (Murray). Where the Thai transplant
  guideline and the international consensus differ, the entry shows both. Murray's *Medical Microbiology*, 9th ed,
  is also the reference for the grouping.
- **83 further organisms named in Murray:** treatment taken from Murray (9th ed) or Mandell (9th ed, 2020) only; Thai
  guidelines have not been checked for them and they have not been clinically proofread. Entries for which neither
  book gives a regimen are left empty.
- **NIH adult and adolescent HIV opportunistic infection guideline:** cryptococcosis, PCP, toxoplasmosis, MAC, CMV, HSV, VZV, syphilis, leishmaniasis, candidiasis, talaromycosis, histoplasmosis, bartonellosis, mpox, microsporidiosis, malaria and TB in HIV.
- **Thai NTP 2021** (TB) and the **Thai national HIV guideline**, as already used in the author's TB Regimen
  Guide and HIV guide.

Every organism names a source. Some HPV type groups list no treatment because their source gives none. Three entries (the *Staphylococcus intermedius* group, the non-pathogenic *Neisseria* and other *Moraxella* species) are named in the handbook's diagrams only and have no regimen: they show N/A. Several rare organisms rest on weak evidence (case series, a regional protocol or an extrapolation from a related organism), and each of those entries says so. The vector,
hospital-acquired and non-pathogenic lists, most endemic areas and many test descriptions are also general
knowledge. A review sheet for a clinician to tick off is kept with the author.

The handbook was read from a scan, partly by OCR; verify any dose you rely on.

## Pictures and microscopy findings

299 organisms show a diagnostic picture and 165 show microscopy findings (mainly from Murray, *Medical Microbiology*,
9th ed); the rest show N/A. Organism cards show only pictures that help identify the organism, grouped by method:
staining, culture (medium named), electron microscopy (viruses only), unstained microscopy, histology or cytology,
and whole parasite or arthropod. Where the picture source does not state the stain, medium or preparation, the card
says so. They have not been clinically proofread. Some are animal samples or related species: read each caption.

Most pictures are from the CDC [Public Health Image Library](https://wwwn.cdc.gov/phil/) (public domain) and
[DPDx](https://www.cdc.gov/dpdx/). Source: CDC; each card credits the provider or photographer and links to the CDC
page. The material is otherwise available on the CDC website free of charge. Its use here does not imply
endorsement by CDC, ATSDR or HHS.

200 pictures (files starting `wm-`, including electron micrographs and disease pictures) are from [Wikimedia Commons](https://commons.wikimedia.org/), each under its own
licence (public domain, CC0, CC BY or CC BY-SA). Each card names the author and licence and links to the file page;
the pictures were resized and converted to JPEG. Their captions were written for this app.

21 pictures (files starting `pmc-`) are figures from open-access journal articles under CC BY 3.0 or 4.0, found
through [Europe PMC](https://europepmc.org/) and downloaded from PubMed Central. Each card names the authors, year
and PMCID and links to the article; the figures were resized and converted to JPEG, and the captions were rewritten
for this app. Keep the `pathogen-map-images` folder next to the page for offline use.

## Diseases

210 organisms list their diseases (*S. aureus* also on MSSA and MRSA); each opens a popup with a hallmark, features,
at-risk group, diagnosis and, where one passed review, a picture. Text is condensed from Murray, *Medical
Microbiology*, 9th ed (chapter summary boxes and the Epidemiology and Laboratory Diagnosis sections); hallmarks are
short phrases taken from each card's own feature text. Thai disease names were supplied for this app. Missing items
show N/A (4 hallmarks, 19 at-risk and 41 diagnosis fields, mostly rare moulds, HACEK and some helminths). Not clinically
proofread. The pictures include clinical photographs, one of genital lesions.

## Infection sites

Twelve infection sites are split into 68 clinical subgroups (encephalitis and undifferentiated fever stay single;
community and hospital pneumonia share one "Pneumonia" group). Each row shows a short first-line choice. Text is
condensed from the Siriraj Handbook of Infectious Disease pages named on each card. A content audit (December 2026)
brought newer sources in where they differ, keeping the handbook regimen in the card's note:

- **Urinary tract infection:** the Thai UTI guideline 2568 (Infectious Disease Association of Thailand) leads the
  cystitis, pyelonephritis, complicated and catheter-related cards, and three new cards (asymptomatic bacteriuria,
  UTI in pregnancy, UTI from multidrug-resistant bacteria). The E. coli and Klebsiella cards follow it too.
- **Endocarditis:** ESC 2023 recommendation tables, with the AHA empirical regimen.
- **Necrotising fasciitis:** IDSA 2014 empirical cover. **Gonorrhoea, chlamydia, trichomoniasis:** CDC 2021 (a Thai
  STI guideline has not been checked). **C. difficile:** IDSA/SHEA 2021. **HIV-2:** DHHS. **CAP:** ATS/IDSA 2019 wording.

Not clinically proofread.

## Editing

The page is hand-edited as a single file; there is no build step. Open `pathogen-map.html` in a browser
to check a change, and check the phone layout at 375 px before publishing.

## Licence

Code, layout and views: Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International
(CC BY-NC-SA 4.0) — see `LICENSE` and `NOTICE`. The condensed drug information belongs to the authors of
the cited sources.
