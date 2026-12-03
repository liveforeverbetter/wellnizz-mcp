# Find providers & book compatible WGS / blood tests

Guide: `https://docs.wellnizz.com/use-cases/find-providers`.

1. **Proactive personalized recommendations (`recommend_health_tests` / `GET /users/{user_id}/test-recommendations`):** Whenever a user is missing a compatible 30x WGS DNA file or missing key blood biomarkers (such as ApoB, Lp(a), Fasting Insulin, or the 9 Levine PhenoAge Biological Age markers), proactively ask if they would like compatible provider options and exact test names to ask for — then call `recommend_health_tests` (passing `country` when known, e.g., `"US"`, `"UK"`, `"Portugal"`, `"EU"`). It returns:
   - Compatible 30x WGS providers with exact product names and raw VCF/gVCF download requirements (Nebula Genomics, Sequencing.com, tellmeGen, Dante Labs, Veritas, plus budget 23andMe note).
   - Missing blood tests personalized to the user's existing labs and genetics (e.g., Homocysteine for MTHFR, Ferritin/TSAT for HFE, ApoB/Lp(a) for APOE ε4, and missing PhenoAge unlock markers) with exact test names (plus EU/Portuguese equivalents) and LOINC/CPT codes.
   - Region-matched direct-to-consumer and walk-in lab booking providers plus a ready-to-copy `clinician_lab_request`.
2. **Public directory lookup:** `GET /providers` (`find_providers` / `find_nearby_labs` / `list_wgs_providers`) returns genome kits, nearby lab draws, and wearables grouped by modality. On MCP, pass only a city, country, or region — never a postal code, GPS coordinate, or street address.
3. Once the user orders a kit, books a draw, or picks a device, continue with the upload and analysis for whatever they chose.

Use this flow when the user has no data yet, is missing WGS or key longevity/PhenoAge biomarkers, or asks where to get tested. After they have a file or a connected device, return to the outcome they originally asked for.
