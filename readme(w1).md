# 📝 Workflow(1) Name: level_2(w1)
## 🔹 1. Manual Trigger

 * Node: **When clicking ‘Test workflow’**

 * Purpose: Lets you run the workflow manually during testing.

## 🔹 2. HTTP Request (RestCountries API)

 * Calls: https://restcountries.com/v3.1/all

 * Query param: fields=name,region,subregion

 * Purpose: Fetches country data (name, region, subregion) for all countries.

## 🔹 3. Airtable (Search Records)

 * Looks up records in your Airtable base (level_2 → Imported table).

 * Purpose: Pulls customer records stored in Airtable.

## 🔹 4. Merge Node

 * Mode: Combine

 * Merge fields:

   * customerCountry (from Airtable)

   * name.common (from RestCountries API)

 * Purpose: Matches customer records with their  
   respective country details from the API.

 * Join mode: Enrich Input 1 → enrich Airtable data  
   with API country info.

## 🔹 5. Airtable (Update Record)

 * Updates the Airtable table (Imported table) with enriched data.

 * Fields mapped:

   * customerID, id, customerCountry,  
    customerEmail,  
    customerSince (existing fields).

   * region and subregion (from API).

 * Matching column: id → ensures correct record gets 
  updated.

# ✅ Final Outcome

This workflow:

1. Starts manually.

2. Pulls fresh country/region data from 
   **RestCountries API.**

3. Searches customer records in **Airtable.**

4. Merges the two datasets by **country name.**

5. Updates Airtable with **region and subregion info** for each customer.

✨ In short → It **enriches customer data in Airtable with geographic details** automatically.