# 📝 Workflow(2) Name: level_2(w2)

## Step-by-step walkthrough (node order & behaviour)

1. Trigger — When clicking ‘Execute workflow’  
   **(Manual Trigger)**

    Starts the workflow when you click **Execute workflow** in the editor. This is the starting point. 

2. HTTP Request — **fetch dataset**

  * URL: https://internal.users.n8n.cloud/webhook/level2-erp

  * Authentication: header auth (credential stored)

  * Header parameter sent: unique_id:  
     a871ec567c26580d7b449544a23038de

  Purpose: pulls the ERP/orders dataset from the course webhook. This becomes one input stream for the next node. 


3. Search records **(Airtable)**

  * Base: app5gRuWVGFz2VSnx (cached name: level_2)

  * Table: tbll7W0O2AoVEznCV (Imported table)

    Purpose: fetch customer records from Airtable (to enrich / join with the ERP orders). Uses your Airtable token credential. 


4. Merge

  * Mode: combine (advanced)

  * Merge by fields: customerID (from node A) ↔   
    customerID (from node B)

    Purpose: join ERP orders with Airtable customer rows so each order now has the corresponding customer data. Output is the merged items. 


5. Sort

  * Sort by orderPrice ** descending.**
    Purpose: orders are sorted so highest price orders come first. 


6. **Split into two parallel flows** (after Sort)
The sorted output goes to two places in parallel:

  * If node (checks region === "Americas") — handles 
    Americas orders (special flow).

  * Loop Over Items (SplitInBatches) — handles the  
    batched CSV generation for the remaining flow. 


## Americas branch (If → ConvertToFile → Gmail → Discord)

7. If **node**

  * Condition (caseSensitive): ={{ $json.region }} 
    == "Americas"
    Purpose: separate Americas orders from the rest. Because caseSensitive is true, region text must match "Americas" exactly. 


8. Convert to File **(JSON)** — **If true** path

  * Operation: toJson, Mode: each

  * Options format: ={{ $json["orderID"] }}.json 
    (creates one .json file per order)

  Purpose: convert each Americas order to a JSON file named like 1234.json. 



9. Send a message **(Gmail)**

  * To: dani97907eje@gmail.com

  * Subject: Order Reports - Americas

  * Message: Attached are the Americas orders in 
    JSON format.

    Purpose: email the generated JSON files as attachments. (The Gmail node is wired directly after the ConvertToFile JSON node.) 


10. Discord **(confirmation for Americas)**

  * Content (expression): =I sent the file using  
    email with the label ID {{$json['labelIds']}}. My ID: a871ec567c26580d7b449544a23038de

   Purpose: post a confirmation message to Discord with the Gmail label IDs (or whatever labelIds returns). 


## Non-Americas / CSV branch (Loop → Set → Date & Time → Convert to CSV → Discord)

11. Loop Over Items **(SplitInBatches)**

   * batchSize: 5 — splits the items into batches of 
     5 so the loop processes 5 orders per run. Purpose: create file(s) per batch. 


12. Edit Fields **(Set)** — inside the loop

   * Assigns 4 fields (pulling them from the current 
     item):

     * customerEmail = {{$json.customerEmail}}

     * region = {{$json.region}}

     * customerSince = {{$json.customerSince}}

     * orderPrice = {{$json.orderPrice}}

       Purpose: reduce / normalize the fields that will go into the CSV (and ensure downstream nodes only get the values you need). 


13. Date & Time **(formatDate)**

   * Operation: formatDate

   * Date: ={{ $json.customerSince }}

   * Output field name: customerSince

   * Options: includeInputFields: true (keeps other  
     fields)

   * **Format used in the UI should be**: MM/DD/YYYY 
     (this matches the scenario requirement — make sure the Format field is set to MM/DD/YYYY).

    Purpose: convert customerSince to the MM/DD/YYYY format while keeping the item’s other fields. 


14. Convert to File1 **(CSV)**

   * This node creates the CSV file for the batch. The workflow has this option set:
   fileName = ={{$runIndex > 0 ? "file_low_orders.csv" : "file_high_orders.csv"}}
   — i.e. when $runIndex == 0 it uses file_high_orders.csv, otherwise file_low_orders.csv.

   * (Make sure the Convert to File is set to produce CSV output and Put Output File in Field is set to data so the binary file is available as $binary.data.)

15. **Discord1** — send the message announcing the  
    CSV file(s)   

    I created the spreadsheet {{$binary.data.fileName}}. My ID: a871ec567c26580d7b449544a23038de
