Some apps delivered by Salesforce include transaction markers that enable you to see fine-grained metrics for actions within those transactions. You can’t create your own transactions.

[[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_transactions.png|alt=octocat]]

Measure | Description |
--- | --- |
Duration |	The page duration since the page start time, in milliseconds.
Start Time |	The start time when the page was last loaded or refreshed, in milliseconds.
Timeline| 	The start and end times of a transaction, represented by a colored bar: <ul> <li>Green — How long the action took on the server</li> <li>Yellow — `XMLHttpRequest` transaction</li> <li>Blue — Queued time until the `XMLHttpRequest` transaction was sent</li> <li>Purple — Custom transaction</li>

	
	
	
