How to make a catalog variable editable only for the approvers

1)Display business rule
2)Client Script

**Display Business Rule:**
Table: sc_task
Advanced: True
When to run: Display
Advanced >> Script

***

```(function executeRule(current, g_scratchpad) {```
    ```g_scratchpad.isApprover = 'false';```
    ```// Query the sysapproval_approver table for the current RITM```
    ```var approvalGR = new GlideRecord('sysapproval_approver');```
    ```approvalGR.addQuery('sysapproval', current.request_item); // 'sysapproval' links to the RITM sys_id```
    ```approvalGR.addQuery('approver', gs.getUserID()); // Check if current user is an approver```
    ```approvalGR.query();```
    
    ```if (approvalGR.next()) {```
        ```g_scratchpad.isApprover = 'true';```
    ```}```
```})(current, g_scratchpad);```

***
**Client Script:**
Type: OnLoad
UI Type: All
Applies to catalog Task: True

Script:
`function onLoad() {`
    `// Check the value passed from the Display Business Rule`
	`g_form.setReadOnly('your_field', true);`
    `if (g_scratchpad.isApprover === 'true') {`
		
        `g_form.setReadOnly('your_field', false);`
		`g_form.setMandatory('your_field',true);`
		
    `} else {`
        `// If the user is not an approver, make the specific variable(s) read-only`
        `g_form.setReadOnly('your_field', true);`
		`g_form.setMandatory('your_field',false); `
		`//g_form.setVisible('your_field',true);`
        `// g_form.setVariablesReadOnly(true); to make all variables read-only`
    `}`
`}`




