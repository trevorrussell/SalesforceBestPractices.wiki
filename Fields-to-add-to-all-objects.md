### Formulas
* **Case Safe ID** - This is useful when creating exported reports to manipulate and update via data loader. When working with Excel and vLookups the case is ignored potentially causing bad record changes. Buy using the case safe ID with vlookups, this issue is avoided. 
  - **Name = {ObjectName} - Case Safe Id**
  - **Formula = CASESAFEID()**
* **Record Count** - This is useful in reports to perform summaries to record counts. It allows for more options to perform various math functions over the standard record count function used in reports.
  - **Name = {ObjectName}-Count**
  - **Formula = 1** (just return a 1 for each record)

### Number Fields
* **Apex Updated** - This field can be updated with the current system time within apex classes and triggers to provide a Validation/Process/Workflow override when the rules are to be bypassed when initiated from Apex
  - **Name = Apex Updated  (Number 18,0)**
  - **Apex Code = {object}.Apex_Updated__c = System.currentTimeMillis*();**
  - **Add to Rule = !(ISCHANGED(Apex_Updated__c))**
