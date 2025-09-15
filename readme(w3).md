# 📝 Workflow(1) Name: level_2(w3)

1) **High-level overview**

     * Workflow name: level_2(p3).

     * Nodes: Error Trigger → Discord.

     * Purpose: when a workflow error occurs in  
       another workflow, this Error Workflow sends a message to your Discord webhook with details (workflow name, error message, last node executed, execution URL) plus your unique ID.

2) **Node: Error Trigger**

     * Node type: n8n-nodes-base.errorTrigger.

     * Role: listens for workflow errors from other 
      workflows that have this workflow configured as their Error Workflow.

     * Output (available to the next nodes): a JSON  
       payload that typically includes fields like:

         * workflow (object, e.g. { name: "...", id: 
           "..." })

         * execution (object containing error,  
           lastNodeExecuted, url, etc.)

         * error (sometimes nested inside execution)

     * The Discord node reads these fields to build  
        the alert message.       


3) **Node: Discord (the sender)**

   * Type: n8n-nodes-base.discord with Webhook 
     authentication (credential Discord Webhook account 2 in your export). 

   * The node’s content parameter in your file is an 
     expression (starts with =) that tries to insert values from the Error Trigger. The stored string in the export is:

                =The workflow {{$json["workflow"]["name"]}} failed, with the error message:{{ $json.execution.error }} {{ $json.execution.error.message }} . Last node executed: {{$json["execution"]["lastNodeExecuted"]}}. Check this workflow execution here: {{$json["execution"]["url"]}} My Unique ID: a871ec567c26580d7b449544a23038de


(You can see this exact content in the exported JSON.)